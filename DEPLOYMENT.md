# Hướng dẫn triển khai CAS SSO — Môi trường mạng nội bộ (Offline)

## Tổng quan kiến trúc

```
┌─────────────────────────────┐        ┌──────────────────────┐
│  Server CAS (Docker)        │        │  Server DB (native)  │
│                             │        │                      │
│  ┌─────────────┐            │  3306  │  MariaDB             │
│  │  CAS :8443  │────────────┼───────▶│  apereo_cas          │
│  └──────┬──────┘            │        └──────────────────────┘
│         │                   │
│  ┌──────▼──────┐            │
│  │  Redis:6379 │            │
│  └─────────────┘            │
└─────────────────────────────┘
```

---

## PHẦN 1 — Chuẩn bị (trên máy có internet)

### 1.1 Yêu cầu máy chuẩn bị

- Docker Desktop đã cài
- Git
- Đã clone project `cas-overlay-template-6.6`

### 1.2 Build image CAS

```bash
cd cas-overlay-template-6.6

# Build image (lần đầu mất 10–20 phút do download Gradle dependencies)
docker compose build
```

### 1.3 Đóng gói images thành file tar

```bash
# Đóng gói CAS image (khoảng 600MB–1GB)
docker save vcx-cas:latest -o vcx-cas.tar

# Đóng gói Redis image (khoảng 15MB)
docker save redis:7-alpine -o redis.tar
```

### 1.4 Tạo SSL certificate cho domain/IP nội bộ

> Thay `CAS_IP` bằng IP thực của server CAS (vd: `10.29.75.50`)

```bash
keytool -genkeypair -alias cas \
  -keyalg RSA -keysize 2048 \
  -keypass changeit -storepass changeit \
  -keystore etc/cas/config/cas.p12 \
  -dname "CN=103.82.20.119, OU=IT, O=VCX, C=VN" \
  -ext "SAN=ip:103.82.20.119,dns:cas.internal" \
  -storetype PKCS12 \
  -validity 3650
```

### 1.5 Tạo JWT private key

JWT private key được dùng để ký token xác thực. Tạo key bằng OpenSSL:

```bash
# Tạo thư mục keys nếu chưa có
mkdir -p etc/cas/config/keys

# Tạo RSA private key (2048 bit)
openssl genrsa -out etc/cas/config/keys/jwt_private.pem 2048

# Xác nhận file được tạo
ls -la etc/cas/config/keys/jwt_private.pem
# Output mong đợi: -rw-r--r-- ... jwt_private.pem
```

**Lưu ý:**
- File `jwt_private.pem` **tuyệt đối không public** — giữ bí mật hoàn toàn
- Phải có quyền read-only cho CAS container
- Nếu mất key này, tất cả JWT cũ sẽ không hợp lệ → user phải login lại

### 1.5a Tạo JWT public key (từ private key)

Public key dùng để **verify JWT** trên backend. Export từ private key:

```bash
# Export public key từ private key (format PEM)
openssl rsa -in etc/cas/config/keys/jwt_private.pem \
  -pubout -out etc/cas/config/keys/jwt_public.pem

# Convert sang format DER (binary) để sử dụng trong Java
openssl rsa -in etc/cas/config/keys/jwt_private.pem \
  -pubout -outform DER -out etc/cas/config/keys/jwt_public.der

# Xác nhận file được tạo
ls -la etc/cas/config/keys/jwt_public.*
```

**Kết quả mong đợi:**
```
-rw-r--r-- ... jwt_public.pem    ← PEM format (text)
-rw-r--r-- ... jwt_public.der    ← DER format (binary)
```

**Sử dụng trong backend (Java):**

File `jwt_public.der` sẽ được đặt trong backend source code và dùng để verify JWT:

```java
// Load public key từ DER file
ClassPathResource resource = new ClassPathResource("keys/jwt_public.der");
byte[] publicKeyBytes = FileCopyUtils.copyToByteArray(resource.getInputStream());

KeyFactory keyFactory = KeyFactory.getInstance("RSA");
X509EncodedKeySpec keySpec = new X509EncodedKeySpec(publicKeyBytes);
PublicKey publicKey = keyFactory.generatePublic(keySpec);

// Dùng để verify JWT
```

**Lưu ý:**
- File `jwt_public.der` có thể public — không bí mật, đặt vào source code backend
- File `jwt_public.pem` là format text của public key, tùy chọn giữ lại
- Chỉ cần `jwt_public.der` trong backend, phần còn lại không cần

### 1.6 Danh sách file cần chuyển lên server

```
cas-overlay-template-6.6/
├── vcx-cas.tar                       ← image CAS
├── redis.tar                         ← image Redis
├── docker-compose.yml
├── .env                              ← chưa điền, điền trên server
└── etc/
    ├── cas/
    │   ├── config/
    │   │   ├── cas.yaml
    │   │   ├── cas.p12                ← cert vừa tạo ở bước 1.4
    │   │   ├── log4j2.xml
    │   │   └── keys/
    │   │       └── jwt_private.pem    ← key vừa tạo ở bước 1.5
    │   └── services/
    │       ├── itportal-100.json
    │       └── angular-dev-3001.json
```

**Chuyển file lên server** (ví dụ dùng `scp`):

```bash
# Tạo thư mục trên server
ssh user@10.29.75.50 "mkdir -p ~/cas-deploy"

# Copy toàn bộ
scp -r vcx-cas.tar redis.tar docker-compose.yml .env etc/ \
    user@10.29.75.50:~/cas-deploy/
```

---

## PHẦN 2 — Chuẩn bị server MariaDB

> Thực hiện trên server cài MariaDB (server DB riêng)

### 2.1 Tạo database và user

```sql
-- Đăng nhập với root
mysql -u root -p

-- Tạo database
CREATE DATABASE IF NOT EXISTS apereo_cas CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

-- Tạo user, cấp quyền từ IP server CAS
-- Thay 10.29.75.50 bằng IP thực của server CAS
CREATE USER 'apereo_cas'@'10.29.75.50' IDENTIFIED BY 'apereo_cas#123';
GRANT ALL PRIVILEGES ON apereo_cas.* TO 'apereo_cas'@'10.29.75.50';
FLUSH PRIVILEGES;
```

### 2.2 Tạo bảng users

```sql
USE apereo_cas;

CREATE TABLE IF NOT EXISTS users (
    user_id       INT UNSIGNED    NOT NULL AUTO_INCREMENT,
    user_name     VARCHAR(100)    NOT NULL,
    password      VARCHAR(255)    NOT NULL,
    full_name     VARCHAR(200)    NULL,
    email         VARCHAR(200)    NULL,
    staff_code    VARCHAR(50)     NULL,
    dept_id       INT UNSIGNED    NULL,
    phone_number  VARCHAR(20)     NULL,
    status        TINYINT(1)      NOT NULL DEFAULT 1,
    active        TINYINT(1)      NOT NULL DEFAULT 1,
    PRIMARY KEY (user_id),
    UNIQUE KEY uq_user_name (user_name)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- Thêm user admin (password: Admin@123 — bcrypt strength 10)
INSERT INTO users (user_name, password, full_name, email, staff_code, dept_id, phone_number)
VALUES (
    'admin',
    '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy',
    'Administrator',
    'admin@company.com',
    'NV001',
    1,
    '0901234567'
);
```

### 2.3 Mở port MariaDB cho server CAS

```bash
# UFW (Ubuntu)
ufw allow from 10.29.75.50 to any port 3306

# firewalld (CentOS/RHEL)
firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="10.29.75.50" port port="3306" protocol="tcp" accept'
firewall-cmd --reload
```

### 2.4 Cấu hình MariaDB lắng nghe kết nối từ xa

```bash
# Mở file config
vi /etc/mysql/mariadb.conf.d/50-server.cnf
# Tìm dòng bind-address và đổi:
bind-address = 0.0.0.0

# Restart MariaDB
systemctl restart mariadb
```

---

## PHẦN 3 — Triển khai trên server CAS

> Thực hiện trên server sẽ chạy Docker (server CAS)

### 3.1 Yêu cầu server

| Thành phần | Tối thiểu     |
|------------|---------------|
| CPU        | 2 core        |
| RAM        | 4 GB          |
| Disk       | 10 GB free    |
| OS         | Ubuntu 20.04+ / CentOS 7+ |
| Docker     | 20.10+        |
| Docker Compose | v2+       |

### 3.2 Cài Docker (offline)

> Nếu server chưa có Docker, tải bộ cài offline từ máy có internet:

```bash
# Trên máy có internet — tải Docker offline packages (Ubuntu)
apt-get download docker-ce docker-ce-cli containerd.io docker-compose-plugin

# Chuyển .deb files lên server rồi cài
dpkg -i containerd.io_*.deb docker-ce-cli_*.deb docker-ce_*.deb docker-compose-plugin_*.deb
systemctl start docker
systemctl enable docker
```

### 3.3 Load Docker images

```bash
cd ~/cas-deploy

docker load -i vcx-cas.tar
docker load -i redis.tar

# Kiểm tra
docker images
```

Kết quả mong đợi:
```
REPOSITORY   TAG       IMAGE ID       SIZE
vcx-cas      latest    xxxxx          ~800MB
redis        7-alpine  xxxxx          ~15MB
```

### 3.4 Cấu hình file .env

```bash
vi ~/cas-deploy/.env
```

Điền thông tin thực tế:

```env
# ── CAS Server ────────────────────────────────────────────────────────────────
CAS_SERVER_NAME=https://103.82.20.119:8443

# ── MariaDB (server DB) ───────────────────────────────────────────────────────
DB_HOST=103.82.20.119          # ← IP server MariaDB
DB_PORT=3306
DB_NAME=apereo_cas
DB_USER=apereo_cas
DB_PASSWORD=apereo_cas#123    # ← đổi password thực

# ── Redis ─────────────────────────────────────────────────────────────────────
REDIS_PASSWORD=sadhsjkh#324skhEW   # ← đổi password thực
```

### 3.5 Mở port firewall server CAS

```bash
# Cho phép truy cập HTTPS CAS từ mạng nội bộ
ufw allow 8443/tcp

# Hoặc firewalld
firewall-cmd --permanent --add-port=8443/tcp
firewall-cmd --reload
```

### 3.6 Khởi động

```bash
cd ~/cas-deploy

docker compose up -d

# Theo dõi log khởi động (mất khoảng 30–60 giây)
docker compose logs -f cas
```

Chờ đến khi thấy dòng:
```
Ready to process requests @ [...]
```

### 3.7 Kiểm tra hoạt động

```bash
# Kiểm tra container
docker compose ps

# Test login endpoint
curl -k https://10.29.75.50:8443/cas/login
# → trả về HTML trang login là OK
```

---

## PHẦN 4 — Cập nhật service registry

Khi deploy domain/IP mới, cần cập nhật pattern trong file service JSON:

**`etc/cas/services/itportal-100.json`** — dòng `serviceId`:

```json
"serviceId": "^(https|http)://(localhost|127\\.0\\.0\\.1|10\\.29\\.75\\..*)(:[0-9]+)?(/.*)?$"
```

> Thêm IP/domain mới vào pattern nếu cần. Watcher tự reload sau 60s, không cần restart.

---

## PHẦN 5 — Vận hành

### Các lệnh thường dùng

```bash
# Xem log CAS realtime
docker compose logs -f cas

# Restart CAS (khi đổi config)
docker compose restart cas

# Dừng tất cả
docker compose down

# Dừng và xóa data Redis
docker compose down -v

# Xem trạng thái
docker compose ps
```

### Cập nhật image CAS mới

> Thực hiện trên máy có internet, sau đó chuyển file tar mới lên server

```bash
# Máy có internet: build lại
docker compose build --no-cache
docker save vcx-cas:latest -o vcx-cas-v2.tar

# Server: load image mới và restart
docker load -i vcx-cas-v2.tar
docker compose up -d --force-recreate cas
```

### Backup Redis data

```bash
# Redis tự snapshot vào volume Docker
# Backup volume
docker run --rm -v cas-deploy_redis_data:/data -v $(pwd):/backup \
  alpine tar czf /backup/redis-backup.tar.gz /data
```

---

---

## PHẦN 6 — Tích hợp Client

### Tổng quan flow

CAS trả về **JWT** làm service ticket. Có 2 flow tuỳ loại client:

```
┌─────────────────────────────────────────────────────────────────┐
│ Flow A — Browser Redirect (Angular / ReactJS)                   │
│                                                                 │
│  Client ──▶ GET /api/auth/login (backend)                       │
│           ──▶ redirect ──▶ CAS /cas/login?service=callback      │
│                ◀── redirect ◀── CAS /callback?ticket=JWT        │
│  Client ◀── JSON claims                                         │
│  Client lưu JWT, gắn vào mọi request: Authorization: Bearer JWT │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│ Flow B — REST API (Mobile / Desktop App)                        │
│                                                                 │
│  App ──▶ POST /cas/v1/tickets {username, password} ──▶ TGT      │
│      ──▶ POST /cas/v1/tickets/{TGT}?service=xxx    ──▶ JWT      │
│  App lưu JWT, gắn vào mọi request: Authorization: Bearer JWT    │
└─────────────────────────────────────────────────────────────────┘
```

---

### 6.1 Angular

#### Cài đặt

Không cần thư viện CAS — tích hợp trực tiếp qua redirect và JWT.

#### `auth.service.ts`

```typescript
import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { Router } from '@angular/router';

@Injectable({ providedIn: 'root' })
export class AuthService {
  private readonly BACKEND = 'http://localhost:8080';
  private readonly TOKEN_KEY = 'cas_jwt';

  constructor(private http: HttpClient, private router: Router) {}

  // Redirect sang CAS login
  login(): void {
    window.location.href = `${this.BACKEND}/api/auth/login`;
  }

  // Gọi sau khi CAS redirect về /callback với ?ticket=xxx
  handleCallback(ticket: string) {
    return this.http.post<any>(`${this.BACKEND}/api/auth/validate`, { token: ticket });
  }

  saveToken(token: string): void {
    sessionStorage.setItem(this.TOKEN_KEY, token);
  }

  getToken(): string | null {
    return sessionStorage.getItem(this.TOKEN_KEY);
  }

  isLoggedIn(): boolean {
    return !!this.getToken();
  }

  logout(): void {
    sessionStorage.removeItem(this.TOKEN_KEY);
    window.location.href = `${this.BACKEND}/api/auth/logout`;
  }
}
```

#### `callback.component.ts`

```typescript
import { Component, OnInit } from '@angular/core';
import { ActivatedRoute, Router } from '@angular/router';
import { AuthService } from '../auth.service';

@Component({ template: '<p>Đang xác thực...</p>' })
export class CallbackComponent implements OnInit {
  constructor(
    private route: ActivatedRoute,
    private router: Router,
    private auth: AuthService
  ) {}

  ngOnInit(): void {
    const ticket = this.route.snapshot.queryParamMap.get('ticket');
    if (!ticket) { this.router.navigate(['/login']); return; }

    this.auth.handleCallback(ticket).subscribe({
      next: (claims) => {
        this.auth.saveToken(ticket);
        // Lưu thêm thông tin user nếu cần
        sessionStorage.setItem('user', JSON.stringify(claims));
        this.router.navigate(['/dashboard']);
      },
      error: () => this.router.navigate(['/login'])
    });
  }
}
```

#### `auth.interceptor.ts` — Tự động gắn JWT vào mọi request

```typescript
import { Injectable } from '@angular/core';
import { HttpInterceptor, HttpRequest, HttpHandler } from '@angular/common/http';
import { AuthService } from './auth.service';

@Injectable()
export class AuthInterceptor implements HttpInterceptor {
  constructor(private auth: AuthService) {}

  intercept(req: HttpRequest<any>, next: HttpHandler) {
    const token = this.auth.getToken();
    if (token) {
      req = req.clone({
        setHeaders: { Authorization: `Bearer ${token}` }
      });
    }
    return next.handle(req);
  }
}
```

#### `auth.guard.ts`

```typescript
import { Injectable } from '@angular/core';
import { CanActivate, Router } from '@angular/router';
import { AuthService } from './auth.service';

@Injectable({ providedIn: 'root' })
export class AuthGuard implements CanActivate {
  constructor(private auth: AuthService, private router: Router) {}

  canActivate(): boolean {
    if (this.auth.isLoggedIn()) return true;
    this.auth.login();
    return false;
  }
}
```

#### `app-routing.module.ts` — Đăng ký route callback

```typescript
const routes: Routes = [
  { path: 'callback', component: CallbackComponent },
  { path: 'dashboard', component: DashboardComponent, canActivate: [AuthGuard] },
  { path: '**', redirectTo: 'dashboard' }
];
```

#### `app.module.ts` — Đăng ký interceptor

```typescript
providers: [
  { provide: HTTP_INTERCEPTORS, useClass: AuthInterceptor, multi: true }
]
```

---

### 6.2 ReactJS

#### `auth.ts` — Utility functions

```typescript
const BACKEND = 'http://localhost:8080';
const TOKEN_KEY = 'cas_jwt';

export const AuthUtils = {
  login: () => { window.location.href = `${BACKEND}/api/auth/login`; },

  logout: () => {
    sessionStorage.removeItem(TOKEN_KEY);
    window.location.href = `${BACKEND}/api/auth/logout`;
  },

  saveToken: (token: string) => sessionStorage.setItem(TOKEN_KEY, token),
  getToken: () => sessionStorage.getItem(TOKEN_KEY),
  isLoggedIn: () => !!sessionStorage.getItem(TOKEN_KEY),

  validateTicket: async (ticket: string) => {
    const res = await fetch(`${BACKEND}/api/auth/validate`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ token: ticket })
    });
    if (!res.ok) throw new Error('Invalid ticket');
    return res.json();
  }
};
```

#### `useAuth.ts` — Hook

```typescript
import { useState, useEffect } from 'react';
import { AuthUtils } from './auth';

export function useAuth() {
  const [user, setUser] = useState<any>(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    const token = AuthUtils.getToken();
    if (token) {
      const saved = sessionStorage.getItem('user');
      if (saved) setUser(JSON.parse(saved));
    }
    setLoading(false);
  }, []);

  return { user, loading, isLoggedIn: AuthUtils.isLoggedIn() };
}
```

#### `CallbackPage.tsx`

```tsx
import { useEffect } from 'react';
import { useNavigate, useSearchParams } from 'react-router-dom';
import { AuthUtils } from '../auth';

export default function CallbackPage() {
  const [params] = useSearchParams();
  const navigate = useNavigate();

  useEffect(() => {
    const ticket = params.get('ticket');
    if (!ticket) { navigate('/login'); return; }

    AuthUtils.validateTicket(ticket)
      .then((claims) => {
        AuthUtils.saveToken(ticket);
        sessionStorage.setItem('user', JSON.stringify(claims));
        navigate('/dashboard');
      })
      .catch(() => navigate('/login'));
  }, []);

  return <p>Đang xác thực...</p>;
}
```

#### `ProtectedRoute.tsx`

```tsx
import { Navigate } from 'react-router-dom';
import { AuthUtils } from '../auth';

export default function ProtectedRoute({ children }: { children: JSX.Element }) {
  if (!AuthUtils.isLoggedIn()) {
    AuthUtils.login();
    return null;
  }
  return children;
}
```

#### `api.ts` — Axios instance tự gắn JWT

```typescript
import axios from 'axios';
import { AuthUtils } from './auth';

const api = axios.create({ baseURL: 'http://localhost:8080' });

api.interceptors.request.use((config) => {
  const token = AuthUtils.getToken();
  if (token) config.headers.Authorization = `Bearer ${token}`;
  return config;
});

api.interceptors.response.use(
  (res) => res,
  (err) => {
    if (err.response?.status === 401) AuthUtils.login();
    return Promise.reject(err);
  }
);

export default api;
```

#### `App.tsx` — Routing

```tsx
import { BrowserRouter, Routes, Route } from 'react-router-dom';
import CallbackPage from './pages/CallbackPage';
import DashboardPage from './pages/DashboardPage';
import ProtectedRoute from './components/ProtectedRoute';

export default function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/callback" element={<CallbackPage />} />
        <Route path="/dashboard" element={
          <ProtectedRoute><DashboardPage /></ProtectedRoute>
        } />
        <Route path="*" element={<Navigate to="/dashboard" />} />
      </Routes>
    </BrowserRouter>
  );
}
```

---

### 6.3 Mobile / Desktop App (REST API)

Mobile app không có browser redirect → dùng **CAS REST Protocol** để lấy JWT trực tiếp bằng username/password.

#### Flow chi tiết

```
1. POST /cas/v1/tickets
   Body: username=admin&password=Admin@123
   → Response 201 Created, Location header chứa TGT URL

2. POST /cas/v1/tickets/{TGT-xxx}
   Body: service=https://10.29.75.50:8443/cas
   → Response 200 OK, body là JWT (service ticket)

3. Gắn JWT vào mọi API call:
   Authorization: Bearer <JWT>
```

#### Android (Kotlin)

```kotlin
object CasAuthManager {
    private const val CAS_URL = "https://10.29.75.50:8443/cas"
    private const val SERVICE  = "https://10.29.75.50:8443/cas"

    suspend fun login(username: String, password: String): String {
        // Bước 1: Lấy TGT
        val tgtResponse = OkHttpClient().newCall(
            Request.Builder()
                .url("$CAS_URL/v1/tickets")
                .post(FormBody.Builder()
                    .add("username", username)
                    .add("password", password)
                    .build())
                .build()
        ).execute()

        val tgtUrl = tgtResponse.header("Location")
            ?: throw Exception("Login failed")

        // Bước 2: Lấy JWT (service ticket)
        val stResponse = OkHttpClient().newCall(
            Request.Builder()
                .url(tgtUrl)
                .post(FormBody.Builder()
                    .add("service", SERVICE)
                    .build())
                .build()
        ).execute()

        return stResponse.body?.string() ?: throw Exception("No ticket")
    }
}
```

#### iOS (Swift)

```swift
class CasAuthManager {
    static let casURL = "https://10.29.75.50:8443/cas"
    static let service = "https://10.29.75.50:8443/cas"

    static func login(username: String, password: String) async throws -> String {
        // Bước 1: Lấy TGT
        var req1 = URLRequest(url: URL(string: "\(casURL)/v1/tickets")!)
        req1.httpMethod = "POST"
        req1.httpBody = "username=\(username)&password=\(password)".data(using: .utf8)
        req1.setValue("application/x-www-form-urlencoded", forHTTPHeaderField: "Content-Type")

        let (_, res1) = try await URLSession.shared.data(for: req1)
        guard let tgtUrl = (res1 as? HTTPURLResponse)?.value(forHTTPHeaderField: "Location")
        else { throw NSError(domain: "CAS", code: 401) }

        // Bước 2: Lấy JWT
        var req2 = URLRequest(url: URL(string: tgtUrl)!)
        req2.httpMethod = "POST"
        req2.httpBody = "service=\(service)".data(using: .utf8)
        req2.setValue("application/x-www-form-urlencoded", forHTTPHeaderField: "Content-Type")

        let (data2, _) = try await URLSession.shared.data(for: req2)
        return String(data: data2, encoding: .utf8) ?? ""
    }
}
```

#### Flutter (Dart)

```dart
class CasAuthService {
  static const _casUrl = 'https://10.29.75.50:8443/cas';
  static const _service = 'https://10.29.75.50:8443/cas';

  Future<String> login(String username, String password) async {
    final client = HttpClient()
      ..badCertificateCallback = (cert, host, port) => true; // self-signed cert

    // Bước 1: Lấy TGT
    final req1 = await client.postUrl(Uri.parse('$_casUrl/v1/tickets'));
    req1.headers.contentType = ContentType('application', 'x-www-form-urlencoded');
    req1.write('username=$username&password=$password');
    final res1 = await req1.close();
    final tgtUrl = res1.headers.value('location') ?? (throw Exception('Login failed'));

    // Bước 2: Lấy JWT
    final req2 = await client.postUrl(Uri.parse(tgtUrl));
    req2.headers.contentType = ContentType('application', 'x-www-form-urlencoded');
    req2.write('service=${Uri.encodeComponent(_service)}');
    final res2 = await req2.close();

    return await res2.transform(utf8.decoder).join();
  }
}
```

---

### 6.4 Lưu ý chung cho tất cả client

#### SSL Self-Signed Certificate

Server nội bộ dùng cert tự ký → client cần trust cert này hoặc bỏ qua verify (chỉ dev):

| Client     | Cách xử lý                                               |
|------------|----------------------------------------------------------|
| Angular    | Không ảnh hưởng (browser trust cert sau khi accept lần đầu) |
| React      | Tương tự Angular                                         |
| Android    | Dùng custom `TrustManager` hoặc add cert vào network config |
| iOS        | Implement `URLSession(_:didReceive:completionHandler:)`  |
| Flutter    | `badCertificateCallback = (cert, host, port) => true`   |

#### Lưu JWT ở đâu

| Client  | Nơi lưu                                   | Ghi chú                    |
|---------|-------------------------------------------|----------------------------|
| Angular | `sessionStorage` hoặc `localStorage`      | sessionStorage an toàn hơn |
| React   | `sessionStorage` hoặc `localStorage`      | sessionStorage an toàn hơn |
| Android | `EncryptedSharedPreferences`              | Không lưu plain text       |
| iOS     | `Keychain`                                | Không lưu `UserDefaults`   |
| Flutter | `flutter_secure_storage`                  | Wrap Keychain / Keystore   |

#### Cấu hình CORS backend (đã có)

File `CorsConfig.java` trong backend-sso đã cho phép `localhost:4200` và `localhost:3000`. Khi deploy domain thật, cập nhật:

```java
config.setAllowedOrigins(List.of(
    "http://localhost:4200",
    "https://app.company.com"    // ← thêm domain thật
));
```

---

## Checklist triển khai

- [ ] Build image và export tar trên máy có internet
- [ ] Tạo SSL cert với IP/domain đúng
- [ ] Chuyển toàn bộ file lên server
- [ ] Cài Docker trên server (nếu chưa có)
- [ ] Tạo DB, user, bảng trên server MariaDB
- [ ] Mở port 3306 trên server MariaDB cho IP server CAS
- [ ] Cấu hình MariaDB bind-address = 0.0.0.0
- [ ] Điền đúng thông tin trong file `.env`
- [ ] Mở port 8443 trên server CAS
- [ ] Load Docker images
- [ ] Chạy `docker compose up -d`
- [ ] Verify: `curl -k https://<CAS_IP>:8443/cas/login` trả về HTML

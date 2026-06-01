# Phần 1 - Phân tích logic

## 1. Vai trò của UserDetailsService trong Spring Security

`UserDetailsService` là thành phần chịu trách nhiệm tải thông tin người dùng từ nguồn dữ liệu (Database, LDAP, API,
v.v.) phục vụ cho quá trình xác thực.

Spring Security cung cấp interface:

```java
public interface UserDetailsService {
    UserDetails loadUserByUsername(String username)
            throws UsernameNotFoundException;
}
```

Khi người dùng đăng nhập:

1. Người dùng nhập username và password.
2. Spring Security gọi `loadUserByUsername()`.
3. `CustomUserDetailsService` truy vấn database.
4. Lấy thông tin:
    - Username
    - Password đã mã hóa
    - Danh sách Roles
5. Trả về đối tượng `UserDetails`.
6. Spring Security sử dụng dữ liệu này để thực hiện xác thực và phân quyền.

### Lợi ích

- Đọc dữ liệu trực tiếp từ database.
- Quản lý người dùng động.
- Không cần khai báo tài khoản cứng trong source code.
- Dễ mở rộng cho hệ thống thực tế.

---

## 2. Vai trò của PasswordEncoder trong Spring Security

`PasswordEncoder` chịu trách nhiệm:

### Mã hóa mật khẩu khi đăng ký

Ví dụ:

```java
String encodedPassword =
        passwordEncoder.encode("mypassword");
```

Kết quả:

```text
$2a$10$3nG8m5...
```

### So sánh mật khẩu khi đăng nhập

Người dùng nhập:

```text
mypassword
```

Spring Security thực hiện:

```java
passwordEncoder.matches(
        rawPassword,
        encodedPassword
        );
```

Nếu khớp:

```text
Authentication Success
```

Nếu không khớp:

```text
Authentication Failed
```

### Lợi ích

- Không lưu mật khẩu gốc trong database.
- Giảm rủi ro rò rỉ thông tin.
- Tăng cường bảo mật hệ thống.

---

## 3. Tại sao lưu mật khẩu Plain Text hoặc dùng NoOpPasswordEncoder rất nguy hiểm?

### Plain Text Password

Ví dụ database:

| username | password    |
|----------|-------------|
| admin    | 123456      |
| user     | password123 |

Nếu database bị lộ:

- Kẻ tấn công đọc được ngay mật khẩu thật.
- Có thể đăng nhập trực tiếp vào hệ thống.
- Có thể thử các mật khẩu này trên:
    - Gmail
    - Facebook
    - Internet Banking
    - Các hệ thống khác

Do nhiều người dùng thường tái sử dụng mật khẩu.

---

### NoOpPasswordEncoder

Ví dụ:

```java
NoOpPasswordEncoder.getInstance()
```

Cơ chế này thực chất không mã hóa gì cả.

```java
123456
```

được lưu nguyên vẹn:

```java
123456
```

Điều này tương đương với lưu mật khẩu dạng plain text.

Spring Security chỉ giữ lại thành phần này nhằm mục đích tương thích ngược và thử nghiệm, không được khuyến nghị sử dụng
trong môi trường thực tế.

---

## 4. Tại sao Plain Text vẫn nguy hiểm dù Database được bảo vệ?

Nhiều người cho rằng chỉ cần bảo vệ database là đủ, nhưng thực tế vẫn tồn tại nhiều nguy cơ:

### Rò rỉ dữ liệu

- SQL Injection
- Backup bị lộ
- Nhân viên nội bộ truy cập trái phép
- Hacker chiếm quyền server
- Lỗi cấu hình cloud storage

Chỉ cần một lần dữ liệu bị lộ:

```text
username + password
```

sẽ bị đọc ngay lập tức.

---

### Credential Stuffing Attack

Kẻ tấn công có thể sử dụng danh sách tài khoản và mật khẩu để thử đăng nhập trên nhiều hệ thống khác nhau.

Ví dụ:

```text
admin / 123456
```

có thể được dùng để thử trên:

- Email
- Mạng xã hội
- Hệ thống doanh nghiệp

gây thiệt hại nghiêm trọng.

---

## 5. Tại sao BCryptPasswordEncoder được khuyến nghị?

Spring Security khuyến nghị sử dụng:

```java

@Bean
public PasswordEncoder passwordEncoder() {
    return new BCryptPasswordEncoder();
}
```

### One-Way Hash

BCrypt là thuật toán băm một chiều.

Ví dụ:

```text
password123
```

được mã hóa thành:

```text
$2a$10$7U0kM9...
```

Không thể giải ngược để lấy lại mật khẩu gốc.

---

### Salt tự động

BCrypt tự động sinh Salt ngẫu nhiên.

Ví dụ:

```text
password123
```

mã hóa lần 1:

```text
$2a$10$ABC...
```

mã hóa lần 2:

```text
$2a$10$XYZ...
```

Mặc dù cùng mật khẩu nhưng kết quả khác nhau.

Điều này giúp chống:

- Rainbow Table Attack
- Dictionary Attack

---

### Chậm có chủ đích

BCrypt được thiết kế để tính toán chậm.

Ví dụ:

```java
new BCryptPasswordEncoder(12);
```

Mỗi lần băm mất nhiều thời gian hơn, khiến việc brute force hàng triệu mật khẩu trở nên rất tốn kém.

---

### Được sử dụng rộng rãi

BCrypt hiện được sử dụng trong:

- Spring Security
- Nhiều hệ thống doanh nghiệp
- Các ứng dụng web hiện đại

và đã được kiểm chứng về độ an toàn trong thời gian dài.

---

## Kết luận

- `UserDetailsService` chịu trách nhiệm tải thông tin người dùng từ database phục vụ xác thực.
- `PasswordEncoder` chịu trách nhiệm mã hóa và kiểm tra mật khẩu.
- Lưu mật khẩu dạng Plain Text hoặc sử dụng `NoOpPasswordEncoder` tạo ra rủi ro bảo mật rất lớn vì mật khẩu có thể bị
  đọc trực tiếp nếu dữ liệu bị rò rỉ.
- `BCryptPasswordEncoder` được khuyến nghị sử dụng vì hỗ trợ cơ chế băm một chiều, Salt tự động và khả năng chống
  brute-force hiệu quả, giúp bảo vệ tài khoản người dùng tốt hơn trong các ứng dụng web hiện đại.

# Phần 2 - Thực thi

## Kiến trúc xác thực với Spring Security, CustomUserDetailsService và BCryptPasswordEncoder

### Sơ đồ luồng xác thực (Graph TD)

```mermaid
graph TD

A[Client Login Request] --> B[Spring Security Filter Chain]

B --> C[Authentication Manager]

C --> D[CustomUserDetailsService]

D --> E[(Database Users Table)]

E --> D

D --> F[UserDetails]

F --> C

C --> G[BCryptPasswordEncoder]

A --> H[Username + Password]

H --> G

G --> I{Password Match?}

I -->|Yes| J[Authentication Success]

I -->|No| K[Authentication Failed]

J --> L[Security Context]
L --> M[Access Granted]

K --> N[Return 401 Unauthorized]
```

---

## Mô tả các thành phần

### 1. Client

Người dùng gửi yêu cầu đăng nhập:

```http
POST /login
```

Body:

```json
{
  "username": "admin",
  "password": "password123"
}
```

---

### 2. Spring Security Filter Chain

Là lớp bảo mật đầu tiên tiếp nhận request.

Nhiệm vụ:

- Chặn request đăng nhập.
- Chuyển thông tin xác thực đến AuthenticationManager.
- Quản lý luồng xác thực của Spring Security.

---

### 3. AuthenticationManager

Đây là thành phần trung tâm của quá trình xác thực.

Nhiệm vụ:

- Nhận username và password từ request.
- Gọi UserDetailsService để lấy thông tin người dùng.
- Gọi PasswordEncoder để kiểm tra mật khẩu.

---

### 4. CustomUserDetailsService

Triển khai interface:

```java
UserDetailsService
```

Ví dụ:

```java

@Service
public class CustomUserDetailsService
        implements UserDetailsService {

    @Override
    public UserDetails loadUserByUsername(
            String username) {

        User user = userRepository
                .findByUsername(username);

        return new User(
                user.getUsername(),
                user.getPassword(),
                authorities
        );
    }
}
```

Nhiệm vụ:

- Truy vấn database.
- Tìm người dùng theo username.
- Lấy:
    - Username
    - Password đã mã hóa
    - Roles
- Trả về UserDetails.

---

### 5. Database

Bảng users:

| id | username  | password  | roles     |
|----|-----------|-----------|-----------|
| 1  | admin     | $2a$10... | ADMIN     |
| 2  | librarian | $2a$10... | LIBRARIAN |

Database chỉ lưu mật khẩu đã được BCrypt hash.

---

### 6. BCryptPasswordEncoder

Ví dụ Bean:

```java

@Bean
public PasswordEncoder passwordEncoder() {
    return new BCryptPasswordEncoder();
}
```

Khi đăng nhập:

Người dùng nhập:

```text
password123
```

Spring Security thực hiện:

```java
passwordEncoder.matches(
        rawPassword,
        encodedPassword
        );
```

BCrypt sẽ:

- Băm lại mật khẩu nhập vào.
- So sánh với hash trong database.
- Trả về true hoặc false.

---

### 7. Authentication Success

Nếu mật khẩu hợp lệ:

```text
Authentication Success
```

Spring Security:

- Tạo Authentication Object.
- Lưu vào SecurityContext.
- Gán Roles cho người dùng.

Ví dụ:

```text
ROLE_ADMIN
ROLE_LIBRARIAN
```

Người dùng được phép truy cập các tài nguyên phù hợp với quyền hạn.

---

### 8. Authentication Failed

Nếu:

- Sai username.
- Sai password.

Spring Security trả về:

```http
401 Unauthorized
```

và từ chối truy cập.

---

## Luồng dữ liệu tổng quát

```text
Client
   |
   v
Security Filter Chain
   |
   v
Authentication Manager
   |
   v
CustomUserDetailsService
   |
   v
Database
   |
   v
UserDetails
   |
   v
BCryptPasswordEncoder
   |
   +--> Match --> SecurityContext --> Access Granted
   |
   +--> Not Match --> 401 Unauthorized
```

## Kết luận

Kiến trúc đề xuất sử dụng Spring Security kết hợp với CustomUserDetailsService để truy xuất thông tin người dùng từ
database và BCryptPasswordEncoder để xác thực mật khẩu đã mã hóa. Quy trình này giúp hệ thống quản lý người dùng linh
hoạt, hỗ trợ nhiều vai trò và đảm bảo mật khẩu không bao giờ được lưu hoặc xử lý dưới dạng plain text, đáp ứng các yêu
cầu bảo mật của ứng dụng hiện đại.
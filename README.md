# 🔐 Laravel Web Application – Secure by Design  

Đây là đồ án cuối kỳ môn **Bảo mật Web** tại Trường Đại học Công nghệ Thông tin – ĐHQG HCM.  
Mục tiêu của dự án là phát triển một ứng dụng thương mại điện tử trên **Laravel 10**, đồng thời triển khai đầy đủ các biện pháp bảo mật dựa trên **OWASP Top 10 (2021)**.  

---

## 🛡️ Trọng tâm bảo mật

### 1. OWASP Top 10 – 2021
Ứng dụng đã triển khai bảo mật cho hầu hết các nhóm lỗ hổng phổ biến:

- **A01: Broken Access Control**  
  - Middleware `Authenticate`, `AuthenticateAdmin` đảm bảo chỉ người dùng hợp lệ và admin mới truy cập được khu vực quan trọng.  
  - Chống truy cập trái phép vào trang quản trị.  

- **A02: Cryptographic Failures**  
  - Mã hóa tất cả cookie qua `EncryptCookies.php`.  
  - Lưu mật khẩu bằng **bcrypt** thay vì plaintext.  

- **A03: Injection**  
  - Middleware `PreventSqlInjection` loại bỏ ký tự nguy hiểm (`' " ; #`).  
  - Middleware `SanitizeInput` mã hóa dữ liệu đầu vào để ngăn **XSS**.  
  - Sử dụng Query Builder thay cho SQL thô để giảm thiểu **SQL Injection**.  

- **A04: Insecure Design**  
  - Tất cả form và AJAX request bắt buộc có **CSRF Token** (`VerifyCsrfToken.php`).  

- **A05: Security Misconfiguration**  
  - Cấu hình `TrustHosts`, `TrustProxies` để chặn request không hợp lệ.  
  - Chặn request trong thời gian bảo trì (`PreventRequestsDuringMaintenance.php`).  

- **A07: Identification & Authentication Failures**  
  - Chính sách mật khẩu mạnh: tối thiểu 8 ký tự, bao gồm chữ hoa/thường, số, ký tự đặc biệt.  
  - Giới hạn số lần đăng nhập sai để ngăn brute-force.  

- **A08: Software & Data Integrity Failures**  
  - `ValidateSignature.php` xác minh chữ ký URL để đảm bảo integrity.  
  - Kiểm tra nguồn thư viện và dependencies.  

- **A09 & A10**  
  - Logging bảo mật các hành vi bất thường.  
  - Cấu hình hạn chế SSRF qua `TrustHosts`.  

---

### 2. Các biện pháp bảo mật bổ sung
- **CSRF Protection:** token tự động nhúng trong form & AJAX.  
- **XSS Protection:** loại bỏ thẻ HTML/script khỏi input, encode đầu ra.  
- **Rate Limiting:** 60 requests/phút/người dùng → giảm thiểu DDoS/spam.  
- **HTTPS Everywhere:** cài đặt SSL và redirect toàn bộ HTTP → HTTPS.  
- **SQL Injection Prevention:** chỉ dùng Query Builder / ORM, không ghép chuỗi SQL.  

---

### 3. Kiểm thử bảo mật
Ứng dụng đã được kiểm thử bằng:  
- **OWASP ZAP**  
- **Acunetix**  

Kết quả:  
- ✅ Đã xử lý phần lớn các lỗi phổ biến.  
- ⚠️ Một số cảnh báo còn tồn tại:  
  - Cross-Domain Misconfiguration (CORS).  
  - Vulnerable JS Library (jQuery v3.1.5).  
  - Thiếu Anti-Clickjacking Header.  

---

## ⚙️ Công nghệ sử dụng
- **Ngôn ngữ:** PHP 8.2.12  
- **Framework:** Laravel 10.38.0  
- **Database:** MySQL  
- **Frontend:** Blade, Bootstrap  

---

## 📊 Mức độ hoàn thành bảo mật
| Mục tiêu bảo mật | Hoàn thành |
|------------------|------------|
| Bảo vệ chống lại CSRF, XSS, SQL Injection | ✅ 95% |
| Chính sách mật khẩu & xác thực | ✅ 100% |
| Triển khai HTTPS | ✅ 100% |
| Kiểm thử & vá lỗi theo OWASP Top 10 | ✅ 90% |

---

## 📚 Tài liệu tham khảo
- [OWASP Top 10 – 2021](https://owasp.org/Top10/)  
- Laravel Security Docs: https://laravel.com/docs/10.x/security  

---

✍️ **Nhóm 9 – NT213.P12.ANTT**  

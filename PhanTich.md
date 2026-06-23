Bạn có thể nộp bài theo mẫu báo cáo sau:

# PHÂN TÍCH RỦI RO VÀ CHIẾN LƯỢC BẢO VỆ REFRESH TOKEN

## 1. Tổng quan

Trong kiến trúc xác thực hiện đại sử dụng JWT, hệ thống thường áp dụng mô hình Access Token và Refresh Token để cân bằng giữa bảo mật và trải nghiệm người dùng.

* Access Token có thời gian sống ngắn (5–15 phút).
* Refresh Token có thời gian sống dài hơn (vài ngày hoặc vài tuần) và được dùng để cấp lại Access Token mới.

Chính vì có tuổi thọ dài nên Refresh Token trở thành mục tiêu có giá trị cao đối với kẻ tấn công. Nếu Refresh Token bị đánh cắp, attacker có thể duy trì quyền truy cập tài khoản trong thời gian dài mà không cần biết mật khẩu của người dùng.

---

# PHẦN 1 - PHÂN TÍCH LOGIC

## 2. Các kịch bản Refresh Token bị đánh cắp

### 2.1. Tấn công XSS (Cross-Site Scripting)

Khi ứng dụng tồn tại lỗ hổng XSS, hacker có thể chèn JavaScript độc hại vào trình duyệt của người dùng.

Ví dụ:

```javascript
localStorage.getItem("refreshToken");
```

Nếu Refresh Token được lưu trong LocalStorage hoặc SessionStorage, mã độc có thể đọc được token và gửi về máy chủ của attacker.

#### Mức độ nguy hiểm

* Cao.
* Không cần biết mật khẩu người dùng.
* Có thể đánh cắp hàng loạt tài khoản.

---

### 2.2. Tấn công Man-in-the-Middle (MITM)

Nếu hệ thống không sử dụng HTTPS hoặc cấu hình TLS không an toàn, attacker có thể chặn lưu lượng mạng giữa client và server.

Khi Refresh Token được truyền qua kết nối không mã hóa:

* Token có thể bị đọc.
* Token có thể bị sao chép.
* Token có thể bị sử dụng lại.

#### Mức độ nguy hiểm

* Rất cao trong môi trường Wi-Fi công cộng.
* Dễ dẫn tới chiếm quyền tài khoản.

---

### 2.3. Lưu trữ không an toàn trên Client

Một số lập trình viên lưu Refresh Token trong:

* LocalStorage
* SessionStorage
* File cấu hình ứng dụng
* Shared Preferences (Android)
* User Defaults (iOS)

Nếu thiết bị bị nhiễm malware hoặc người dùng cài đặt phần mềm độc hại, Refresh Token có thể bị đọc trực tiếp.

#### Mức độ nguy hiểm

* Cao.
* Đặc biệt nguy hiểm với Mobile App và Desktop App.

---

### 2.4. Rò rỉ Database

Trong nhiều hệ thống, Refresh Token được lưu trong database để phục vụ cơ chế Revoke.

Nếu database bị xâm nhập:

* Attacker có thể lấy toàn bộ Refresh Token.
* Có thể chiếm quyền nhiều tài khoản cùng lúc.

#### Mức độ nguy hiểm

* Rất cao.
* Ảnh hưởng diện rộng.

---

## 3. Hậu quả khi Refresh Token bị lộ

### 3.1. Duy trì truy cập trái phép dài hạn

Attacker liên tục sử dụng Refresh Token để:

* Tạo Access Token mới.
* Truy cập tài khoản người dùng.
* Không cần biết mật khẩu.

---

### 3.2. Chiếm quyền tài khoản

Trong hệ thống ngân hàng hoặc tài chính:

* Xem thông tin cá nhân.
* Xem lịch sử giao dịch.
* Thực hiện giao dịch trái phép.
* Thay đổi thông tin tài khoản.

---

### 3.3. Khó bị phát hiện

Do Refresh Token vẫn hợp lệ nên:

* Request trông hoàn toàn hợp pháp.
* Nhật ký hệ thống khó phân biệt với người dùng thật.

---

### 3.4. Thiệt hại tài chính và uy tín

Hậu quả có thể bao gồm:

* Mất tiền của khách hàng.
* Vi phạm quy định bảo mật.
* Mất uy tín doanh nghiệp.
* Bị xử phạt pháp lý.

---

## 4. Đánh giá cơ chế Revoke Token hiện tại

### Ưu điểm

* Có thể vô hiệu hóa Refresh Token trước thời hạn.
* Hỗ trợ chức năng Logout.
* Giảm rủi ro khi phát hiện sự cố.

### Hạn chế

Cơ chế Revoke Token không phải là giải pháp tuyệt đối.

Kịch bản:

1. Refresh Token A bị đánh cắp.
2. Hacker sử dụng A trước người dùng.
3. Hệ thống cấp Refresh Token B mới.
4. Token A bị thu hồi.
5. Hacker hiện đã sở hữu B.

Kết quả:

* Hacker vẫn tiếp tục duy trì quyền truy cập.
* Revoke Token A không còn ý nghĩa.

Ngoài ra:

* Revoke cần truy vấn database.
* Tăng chi phí hệ thống.
* Không phát hiện được hành vi bất thường nếu chỉ dựa vào trạng thái token.

---

## 5. Chiến lược bảo vệ nâng cao

### 5.1. Lưu Refresh Token trong HTTP-Only Cookie

Cấu hình:

```text
HttpOnly = true
Secure = true
SameSite = Strict
```

Ưu điểm:

* JavaScript không thể đọc token.
* Chống XSS hiệu quả.
* Giảm nguy cơ đánh cắp token từ trình duyệt.

Đây là phương pháp được khuyến nghị trong các hệ thống tài chính và ngân hàng.

---

### 5.2. Bắt buộc HTTPS/TLS

Toàn bộ quá trình truyền token phải sử dụng:

```text
HTTPS
TLS 1.2+
```

Ưu điểm:

* Chống MITM.
* Chống nghe lén.
* Chống sửa đổi dữ liệu khi truyền tải.

---

### 5.3. Refresh Token Rotation

Nguyên tắc:

Mỗi lần Refresh Token được sử dụng:

```text
Refresh Token cũ → bị thu hồi
Refresh Token mới → được cấp phát
```

Ví dụ:

```text
RT1 → RT2 → RT3 → RT4
```

Nếu hacker sử dụng lại RT1:

* Hệ thống phát hiện RT1 đã bị dùng.
* Đánh dấu hành vi đáng ngờ.
* Khóa toàn bộ chuỗi token.

Ưu điểm:

* Giảm đáng kể thời gian khai thác.
* Phát hiện token bị đánh cắp nhanh hơn.

---

### 5.4. Device Binding

Liên kết Refresh Token với:

* Device ID
* Browser Fingerprint
* User Agent

Khi token được sử dụng từ thiết bị khác:

* Từ chối cấp Access Token.
* Yêu cầu đăng nhập lại.

Ưu điểm:

* Ngăn chặn sử dụng token trên thiết bị lạ.

---

### 5.5. Phát hiện hành vi bất thường

Hệ thống cần theo dõi:

* Địa chỉ IP.
* Quốc gia truy cập.
* Thiết bị đăng nhập.
* Tần suất refresh token.

Ví dụ:

```text
08:00 - Việt Nam
08:05 - Hoa Kỳ
```

Khoảng cách địa lý bất khả thi.

Hệ thống nên:

* Khóa phiên.
* Yêu cầu xác thực lại.
* Gửi cảnh báo bảo mật.

---

### 5.6. Blacklist và Revoke toàn bộ phiên

Khi phát hiện rủi ro:

* Thu hồi toàn bộ Refresh Token.
* Yêu cầu đăng nhập lại.
* Ghi log bảo mật.

Đặc biệt quan trọng đối với:

* Ngân hàng.
* Ví điện tử.
* Chứng khoán.

---

### 5.7. Mã hóa hoặc Hash Refresh Token trong Database

Không lưu token dạng plaintext.

Ví dụ:

```text
Refresh Token
→ SHA-256
→ Lưu Database
```

Nếu DB bị lộ:

* Attacker không thể sử dụng trực tiếp token.

---

# PHẦN 2 - KẾT LUẬN

Refresh Token là thành phần quan trọng giúp duy trì trải nghiệm đăng nhập liền mạch, nhưng đồng thời cũng là mục tiêu có giá trị cao đối với kẻ tấn công. Các nguy cơ phổ biến bao gồm XSS, MITM, lưu trữ không an toàn trên client và rò rỉ cơ sở dữ liệu.

Cơ chế Revoke Token chỉ giải quyết một phần vấn đề và vẫn tồn tại nhiều hạn chế trong các tình huống tấn công thực tế. Vì vậy, hệ thống sản phẩm cần triển khai đồng thời nhiều lớp bảo vệ như HTTP-Only SameSite Cookie, HTTPS bắt buộc, Refresh Token Rotation, Device Binding, phát hiện hành vi bất thường, Blacklist Token và Hash Refresh Token trong Database.

Sự kết hợp của các biện pháp này giúp giảm thiểu đáng kể khả năng chiếm quyền tài khoản, nâng cao mức độ an toàn cho hệ thống tài chính ngân hàng và bảo vệ hiệu quả tài sản của người dùng.

# Phân tích lỗi JWT - MovieTicketJwtExample

## Nguyên nhân lỗi "Invalid JWT"

### Vấn đề chính
Lỗi xảy ra tại dòng code:
```java
Key differentKey = Keys.secretKeyFor(SignatureAlgorithm.HS256);
```

Và việc sử dụng `differentKey` để giải mã token:
```java
Jwts.parserBuilder()
        .setSigningKey(differentKey)  // SAI: Sử dụng key khác với key ký
        .build()
        .parseClaimsJws(jwtToken);
```

### Giải thích chi tiết

1. **Quy trình tạo JWT:**
   - Token được ký bằng `Key key = Keys.secretKeyFor(SignatureAlgorithm.HS256)`
   - Signature của JWT được tạo ra bằng cách hash header + payload + secret key

2. **Quy trình xác minh JWT:**
   - Khi parse token, hệ thống tính toán lại signature từ header + payload + signing key
   - So sánh với signature trong token
   - Nếu khớp → token hợp lệ
   - Nếu không khớp → token không hợp lệ

3. **Vấn đề trong code:**
   - Key dùng để ký (`key`) và key dùng để verify (`differentKey`) là **hai key hoàn toàn khác nhau**
   - `Keys.secretKeyFor()` tạo ra key ngẫu nhiên mỗi lần gọi
   - Do đó, signature tính toán lại không khớp với signature trong token

### Cách khắc phục
Sử dụng **cùng một Secret Key** cho cả việc tạo và xác minh JWT:
```java
// Sử dụng cùng key để verify
Jwts.parserBuilder()
        .setSigningKey(key)  // ĐÚNG: Sử dụng cùng key đã ký
        .build()
        .parseClaimsJws(jwtToken);
```

### Bài học quan trọng
- JWT sử dụng symmetric encryption (HS256) yêu cầu **cùng một secret key** ở cả hai đầu
- Trong thực tế, secret key phải được lưu trữ an toàn và sử dụng nhất quán
- Không bao giờ tạo key mới khi verify token đã được ký bởi key khác

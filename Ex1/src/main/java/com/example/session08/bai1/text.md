## Phần 1 - Phân tích logic

Đoạn code trên gây ra 2 lỗi chính:

### 1. Lọt khoảng trắng vào Database
Trong `AddressDto`, hệ thống đang dùng annotation `@NotNull` cho các trường `receiverName` và `detailedAddress`.

Tuy nhiên, `@NotNull` chỉ kiểm tra giá trị **khác `null`**, chứ **không kiểm tra chuỗi rỗng** hoặc chuỗi chỉ chứa khoảng trắng.

Ví dụ:
- `null` → bị chặn
- `""` → không bị chặn
- `"   "` → không bị chặn

Vì vậy, khi người dùng nhập toàn dấu cách vào ô địa chỉ, dữ liệu đó vẫn vượt qua validation và được lưu xuống database.

### 2. Không chặn được request từ Postman, dễ gây lỗi 500
Trong `UserController`, method đang nhận dữ liệu bằng:

```java
public ResponseEntity<String> updateAddress(@RequestBody AddressDto addressDto)
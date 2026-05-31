# Phân tích bài 3 - Bảo mật động bằng Custom Annotation

## Input / Output

### Input
- Gọi các hàm giao dịch có hoặc không yêu cầu OTP.
- OTP có thể hợp lệ, sai, rỗng hoặc `null`.

### Output
- OTP hợp lệ → giao dịch thành công.
- OTP rỗng/null → `IllegalArgumentException`.
- OTP sai → `RuntimeException`.
- Các hàm không yêu cầu OTP hoạt động bình thường.

## Tại sao dùng Custom Annotation?

- `@RequiresOTP` thể hiện rõ method nào cần xác thực OTP.
- Không phụ thuộc vào quy ước đặt tên method.
- Dễ mở rộng, chỉ cần thêm annotation cho chức năng mới.
- Tách biệt logic bảo mật khỏi logic nghiệp vụ, giúp code dễ bảo trì hơn.
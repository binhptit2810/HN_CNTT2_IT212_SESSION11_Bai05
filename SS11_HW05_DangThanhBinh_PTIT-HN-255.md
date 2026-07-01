# Bài 5: Bài Tập Sáng Tạo - Xây Dựng Workflow Tích Hợp

## 1. Thiết kế luồng (What & Why)

### Input

- orderAmount (Giá trị đơn hàng)
- isWeekend (Có phải Thứ 7 hoặc Chủ Nhật hay không)
- isVip (Khách hàng VIP hay không)

### Output

- loyaltyPoints (Tổng số điểm thưởng sau khi áp dụng tất cả ưu đãi)

### Luồng xử lý

```text id="n6kh3d"
                +------------------+
                |   Nhập dữ liệu   |
                +------------------+
                         |
                         v
          Tính điểm = orderAmount / 100000
                         |
                         v
          Có phải cuối tuần?
              |               |
            Có               Không
              |               |
      Điểm x 2           Giữ nguyên
              |
              v
         Khách VIP?
          |         |
         Có       Không
          |         |
   Điểm +20%   Giữ nguyên
          |
          v
     Trả về kết quả
```

### Các bước xử lý

1. Nhận giá trị đơn hàng.
2. Cứ mỗi 100.000 VNĐ được 1 điểm thưởng.
3. Nếu mua vào Thứ 7 hoặc Chủ Nhật thì nhân đôi số điểm.
4. Nếu khách hàng là VIP thì cộng thêm 20% sau khi đã áp dụng ưu đãi cuối tuần.
5. Trả về tổng số điểm thưởng.

---

## 2. Workflow / Mega-Prompt

```text id="q8mvx2"
Đóng vai Senior Java Developer và Software Architect.

Nhiệm vụ:
Xây dựng tính năng Loyalty Points cho hệ thống TechShop.

Ngữ cảnh:
Business Rule:
- Cứ tiêu 100.000 VNĐ được 1 điểm.
- Nếu mua vào Thứ 7 hoặc Chủ Nhật thì nhân đôi số điểm.
- Sau khi tính điểm cuối tuần, khách VIP được cộng thêm 20%.
- Nếu giá trị đơn hàng âm thì ném IllegalArgumentException.

Yêu cầu:
1. Sinh class Java LoyaltyPointCalculator.
2. Viết Javadoc đầy đủ cho class và phương thức.
3. Áp dụng Clean Code.
4. Viết Unit Test bằng JUnit 5.
5. Bao phủ các trường hợp:
   - Đơn hàng bình thường.
   - Đơn hàng cuối tuần.
   - Khách VIP.
   - Cuối tuần và VIP.
   - Đơn hàng bằng 0.
   - Đơn hàng âm.
6. Chỉ trả về:
   - Mã nguồn Java.
   - Mã nguồn Unit Test.
   - Không giải thích ngoài code.
```

---

## 3. Text Log cuộc hội thoại

**User:**

```text id="jlwmk7"
Đóng vai Senior Java Developer và Software Architect.

Nhiệm vụ:
Xây dựng tính năng Loyalty Points cho hệ thống TechShop.

Business Rule:
- Cứ tiêu 100.000 VNĐ được 1 điểm.
- Nếu mua vào Thứ 7 hoặc Chủ Nhật thì nhân đôi số điểm.
- Sau khi tính điểm cuối tuần, khách VIP được cộng thêm 20%.
- Nếu giá trị đơn hàng âm thì ném IllegalArgumentException.

Sinh class Java, bổ sung Javadoc và viết Unit Test bằng JUnit 5 bao phủ các trường hợp:
- Bình thường
- Cuối tuần
- VIP
- Cuối tuần + VIP
- Đơn hàng bằng 0
- Đơn hàng âm
```

**AI:**

```text id="g1i5nx"
Đã sinh thành công:

- Class LoyaltyPointCalculator bằng Java.
- Javadoc đầy đủ cho class và phương thức.
- Unit Test JUnit 5 bao phủ:
  + Đơn hàng bình thường.
  + Đơn hàng cuối tuần.
  + Khách VIP.
  + Cuối tuần và VIP.
  + Đơn hàng bằng 0.
  + Đơn hàng âm (IllegalArgumentException).

Mã nguồn tuân thủ Clean Code và đúng Business Rule đã cung cấp.
```

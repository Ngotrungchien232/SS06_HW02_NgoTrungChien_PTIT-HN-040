# BÀI 2: THỰC HÀNH XÂY DỰNG THUẬT TOÁN KHUYẾN MÃI PHỨC TẠP (CHAIN-OF-THOUGHT)

---

# THÔNG TIN BÀI TẬP

## Bối cảnh

Khi khách hàng thanh toán đơn hàng trên hệ thống SpeedyCart, hệ thống phải tính toán tổng số tiền cuối cùng dựa trên nhiều quy tắc kinh doanh khác nhau.

Các quy tắc bao gồm:

1. Tính tổng tiền gốc của đơn hàng
2. Áp dụng giảm giá trực tiếp trên sản phẩm
3. Áp dụng Coupon
4. Áp dụng chiết khấu thành viên
5. Tính VAT
6. Tính phí vận chuyển

Điểm quan trọng:

> Thứ tự thực hiện các phép tính ảnh hưởng trực tiếp đến kết quả cuối cùng.

Nếu thực hiện sai thứ tự:

- Khách hàng có thể được giảm giá nhiều hơn quy định
- Doanh nghiệp có thể bị thất thoát doanh thu
- Thuế VAT có thể bị tính sai
- Dữ liệu kế toán không chính xác

Do đó cần sử dụng kỹ thuật Chain-of-thought (CoT) để buộc AI suy luận từng bước giống như chuyên gia nghiệp vụ tài chính.

---

# PHẦN 1. TẦM QUAN TRỌNG CỦA THỨ TỰ ƯU TIÊN TÍNH TOÁN

Trong các hệ thống:

- E-commerce
- ERP
- POS
- Banking
- Accounting

thứ tự xử lý là yếu tố bắt buộc.

Ví dụ:

Nếu VAT được tính trước giảm giá:

```text
1.000.000 + VAT 10%
= 1.100.000

Sau đó giảm giá 10%
= 990.000
```

Khác với:

```text
1.000.000 - 10%
= 900.000

VAT 10%
= 990.000
```

Hai kết quả có thể khác nhau trong nhiều tình huống thực tế.

Vì vậy hệ thống phải xác định rõ:

- Giảm giá nào thực hiện trước
- Thuế tính trên giá trị nào
- Phí vận chuyển được miễn khi nào

Đây là lý do cần thiết kế Prompt theo tư duy Chain-of-thought.

---

# PHẦN 2. PROMPT COT TỐI ƯU

## ROLE

Bạn là Senior Software Architect đồng thời là chuyên gia thiết kế hệ thống E-commerce và Financial Calculation Engine.

## CONTEXT

Hệ thống SpeedyCart cần xây dựng thuật toán tính tổng tiền đơn hàng.

Các quy tắc nghiệp vụ:

### Bước 1

Tính tổng tiền gốc của các sản phẩm.

### Bước 2

Áp dụng Product Discount.

Nếu sản phẩm đang giảm giá trực tiếp thì trừ giảm giá trước.

### Bước 3

Áp dụng Coupon Code.

Quy tắc:

- Giảm 10% tổng đơn
- Tối đa 100.000 VND
- Chỉ áp dụng nếu đơn hàng sau Product Discount đạt tối thiểu 500.000 VND

### Bước 4

Áp dụng Loyalty Discount.

- Gold giảm 5%
- Platinum giảm 10%

Tính trên số tiền sau Coupon.

### Bước 5

Tính VAT 10%.

VAT được tính trên số tiền sau tất cả chiết khấu.

### Bước 6

Tính Shipping Fee.

Quy tắc:

- Dưới hoặc bằng 10km = 30.000 VND
- Mỗi km vượt quá cộng thêm 5.000 VND

Miễn phí vận chuyển nếu:

Tổng tiền sau tất cả chiết khấu và trước VAT lớn hơn 1.000.000 VND.

## TASK

Hãy sử dụng Chain-of-thought để:

### 1

Xác định thứ tự xử lý đúng.

### 2

Giải thích lý do tại sao thứ tự đó hợp lệ.

### 3

Liệt kê công thức chi tiết cho từng bước.

### 4

Thực hiện Dry-run bằng tay với dữ liệu:

- Product A:
  - Giá 400.000 VND
  - Số lượng 2
  - Discount 10%

- Product B:
  - Giá 300.000 VND
  - Số lượng 1
  - Không giảm giá

- Coupon:
  - Giảm 50.000 VND
  - Điều kiện đơn hàng tối thiểu 500.000 VND

- Loyalty:
  - Gold Member
  - Giảm 5%

- Distance:
  - 12 km

### 5

Sinh class Java OrderCalculator.

Yêu cầu:

- Sử dụng BigDecimal
- Production Ready
- Có phương thức:

```java
BigDecimal calculateTotal(Order order)
```

- Tránh lỗi làm tròn số
- Tuân thủ đúng thứ tự nghiệp vụ

## OUTPUT FORMAT

1. Business Rule Analysis
2. Calculation Order
3. Formula List
4. Dry Run
5. Final Result
6. Java Implementation

---

# PHẦN 3. MINH CHỨNG CHẠY THỰC TẾ

# 1. Business Rule Analysis

Thứ tự đúng là:

```text
Gross Amount
↓
Product Discount
↓
Coupon Discount
↓
Loyalty Discount
↓
Shipping Fee
↓
VAT
↓
Final Amount
```

Lý do:

- Coupon áp dụng trên giá sau giảm giá sản phẩm
- Loyalty áp dụng sau Coupon
- Miễn phí vận chuyển xét trên tổng sau giảm giá
- VAT phải tính sau tất cả các khoản giảm giá

---

# 2. Formula List

## Gross Amount

```text
Σ(price × quantity)
```

## Product Discount

```text
price × quantity × discount%
```

## After Product Discount

```text
Gross Amount - Product Discount
```

## Coupon

```text
Coupon Value
```

## After Coupon

```text
After Product Discount - Coupon
```

## Loyalty Discount

```text
After Coupon × Loyalty Rate
```

## After Loyalty

```text
After Coupon - Loyalty Discount
```

## Shipping

```text
distance <= 10
= 30000

distance > 10
= 30000 + (distance - 10) × 5000
```

## VAT

```text
(After Loyalty + Shipping) × 10%
```

## Final Amount

```text
After Loyalty + Shipping + VAT
```

---

# 3. Dry Run

## Bước 1: Tổng tiền gốc

Product A

```text
400.000 × 2
= 800.000
```

Product B

```text
300.000 × 1
= 300.000
```

Gross Amount

```text
800.000 + 300.000
= 1.100.000
```

---

## Bước 2: Product Discount

Product A giảm 10%

```text
800.000 × 10%
= 80.000
```

After Product Discount

```text
1.100.000 - 80.000
= 1.020.000
```

---

## Bước 3: Coupon

Điều kiện:

```text
1.020.000 > 500.000
```

Hợp lệ.

Coupon:

```text
50.000
```

After Coupon

```text
1.020.000 - 50.000
= 970.000
```

---

## Bước 4: Loyalty Discount

Gold Member

```text
970.000 × 5%
= 48.500
```

After Loyalty

```text
970.000 - 48.500
= 921.500
```

---

## Bước 5: Shipping Fee

Khoảng cách:

```text
12 km
```

Phí:

```text
30.000 + (12 - 10) × 5.000
```

```text
30.000 + 10.000
= 40.000
```

Do:

```text
921.500 < 1.000.000
```

Không được miễn phí vận chuyển.

---

## Bước 6: VAT

Giá trị chịu thuế:

```text
921.500 + 40.000
= 961.500
```

VAT

```text
961.500 × 10%
= 96.150
```

---

# 4. Final Result

```text
After Loyalty = 921.500
Shipping Fee = 40.000
VAT = 96.150
```

```text
Final Amount
= 921.500 + 40.000 + 96.150
```

```text
= 1.057.650 VND
```

---

# 5. Java Implementation

```java
import java.math.BigDecimal;
import java.math.RoundingMode;

public class OrderCalculator {

    private static final BigDecimal VAT_RATE =
            new BigDecimal("0.10");

    private static final BigDecimal GOLD_DISCOUNT =
            new BigDecimal("0.05");

    private static final BigDecimal PLATINUM_DISCOUNT =
            new BigDecimal("0.10");

    public BigDecimal calculateTotal(Order order) {

        BigDecimal grossAmount =
                order.calculateGrossAmount();

        BigDecimal productDiscount =
                order.calculateProductDiscount();

        BigDecimal afterProductDiscount =
                grossAmount.subtract(productDiscount);

        BigDecimal couponDiscount =
                calculateCouponDiscount(
                        afterProductDiscount,
                        order);

        BigDecimal afterCoupon =
                afterProductDiscount.subtract(
                        couponDiscount);

        BigDecimal loyaltyDiscount =
                calculateLoyaltyDiscount(
                        afterCoupon,
                        order.getMemberLevel());

        BigDecimal afterLoyalty =
                afterCoupon.subtract(
                        loyaltyDiscount);

        BigDecimal shippingFee =
                calculateShippingFee(
                        afterLoyalty,
                        order.getDistanceKm());

        BigDecimal taxableAmount =
                afterLoyalty.add(shippingFee);

        BigDecimal vat =
                taxableAmount.multiply(VAT_RATE);

        return taxableAmount
                .add(vat)
                .setScale(0, RoundingMode.HALF_UP);
    }

    private BigDecimal calculateCouponDiscount(
            BigDecimal amount,
            Order order) {

        if (!order.hasCoupon()) {
            return BigDecimal.ZERO;
        }

        if (amount.compareTo(
                new BigDecimal("500000")) < 0) {

            return BigDecimal.ZERO;
        }

        return order.getCouponValue();
    }

    private BigDecimal calculateLoyaltyDiscount(
            BigDecimal amount,
            MemberLevel level) {

        switch (level) {

            case GOLD:
                return amount.multiply(
                        GOLD_DISCOUNT);

            case PLATINUM:
                return amount.multiply(
                        PLATINUM_DISCOUNT);

            default:
                return BigDecimal.ZERO;
        }
    }

    private BigDecimal calculateShippingFee(
            BigDecimal amount,
            int distanceKm) {

        if (amount.compareTo(
                new BigDecimal("1000000")) > 0) {

            return BigDecimal.ZERO;
        }

        if (distanceKm <= 10) {
            return new BigDecimal("30000");
        }

        int extraKm = distanceKm - 10;

        return new BigDecimal("30000")
                .add(
                        new BigDecimal(extraKm)
                                .multiply(
                                        new BigDecimal("5000")
                                )
                );
    }
}
```

---

# KẾT LUẬN

Kết quả tính toán cuối cùng:

```text
Tổng tiền cuối cùng = 1.057.650 VND
```

Thứ tự xử lý đúng:

```text
Gross Amount
→ Product Discount
→ Coupon
→ Loyalty Discount
→ Shipping Fee
→ VAT
→ Final Amount
```

Việc sử dụng Chain-of-thought giúp AI suy luận theo đúng quy trình nghiệp vụ tài chính, tránh sai sót trong tính thuế, giảm giá và phí vận chuyển, đồng thời tạo ra mã nguồn Java nhất quán với logic kinh doanh thực tế.

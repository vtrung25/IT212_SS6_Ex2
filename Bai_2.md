# BÀI 2: Thực hành Xây dựng Thuật toán Khuyến mãi Phức tạp (Chain-of-thought - CoT)

## 1. Tầm quan trọng của thứ tự ưu tiên tính toán trong các nghiệp vụ kế toán/tài chính

Trong các hệ thống phần mềm tài chính, kế toán và thương mại điện tử, thứ tự ưu tiên thực hiện các quy tắc tính tiền không đơn thuần là vấn đề logic lập trình mà còn ảnh hưởng trực tiếp đến tính pháp lý, tính minh bạch tài chính và lợi nhuận của doanh nghiệp. Việc thực hiện sai thứ tự tính toán sẽ dẫn đến các hậu quả nghiêm trọng:

1.  **Tính hợp pháp về Thuế (VAT Compliance):** Theo quy định của Luật Thuế tại hầu hết các quốc gia (bao gồm Việt Nam), thuế VAT được tính trên giá trị bán thực tế của hàng hóa dịch vụ sau khi đã trừ đi các khoản chiết khấu, giảm giá thương mại hợp lệ. Nếu cộng thuế VAT trước khi trừ mã giảm giá (coupon) hoặc chiết khấu thành viên, doanh nghiệp sẽ tính sai tiền thuế phải nộp, dẫn đến việc kê khai sai thuế hoặc gây thiệt hại không đáng có cho người tiêu dùng.
2.  **Tránh thất thoát tài chính (Financial Leakage):** Việc áp dụng các chiết khấu theo tỉ lệ phần trăm (như Coupon 10% hay Loyalty 5%) ở các vị trí khác nhau trong chuỗi tính toán sẽ cho ra số tiền giảm giá cuối cùng khác nhau.
    *   *Ví dụ:* Nếu áp dụng Loyalty Discount trước rồi mới áp dụng Coupon, số tiền được giảm bởi Coupon sẽ giảm đi, hoặc ngược lại. Việc cố định thứ tự ưu tiên rõ ràng giúp doanh nghiệp kiểm soát chính xác ngân sách khuyến mãi.
3.  **Tính hợp lý của chính sách vận chuyển (Shipping Rules):** Phí vận chuyển thường được hỗ trợ (miễn phí) dựa trên tổng giá trị đơn hàng thực tế mà khách hàng chi trả (sau khi trừ chiết khấu và trước thuế). Nếu tính phí vận chuyển trước khi áp dụng coupon, một đơn hàng ban đầu trị giá 1,050,000 VND (được miễn phí vận chuyển) sau khi áp dụng coupon giảm 100,000 VND chỉ còn 950,000 VND lẽ ra phải chịu phí vận chuyển, nhưng nếu tính sai thứ tự sẽ dẫn đến việc hệ thống vẫn miễn phí vận chuyển, gây thất thoát chi phí logistics cho doanh nghiệp.

Vì vậy, việc thiết kế một thuật toán tính tiền có cấu trúc và thứ tự ưu tiên nghiêm ngặt là yêu cầu bắt buộc đối với một hệ thống E-commerce chuẩn chỉ.

---

## 2. Nội dung Prompt CoT (Chain-of-thought) do bạn thiết kế

Dưới đây là prompt áp dụng kỹ thuật CoT giúp AI suy luận từng bước một cách chặt chẽ:

```text
[ROLE & CONTEXT]
Bạn là một Chuyên gia Logic Nghiệp vụ (Business Logic Expert) kiêm Kỹ sư Phần mềm Backend cao cấp. Bạn đang chịu trách nhiệm thiết kế thuật toán tính toán tổng tiền đơn hàng (Order Calculator) cho nền tảng thương mại điện tử SpeedyCart.

[TASK & OBJECTIVE]
Hãy phân tích nghiệp vụ, lập công thức tính toán và lập trình lớp Java tính tổng tiền đơn hàng một cách chính xác tuyệt đối, tránh sai số làm tròn tiền tệ.

[INSTRUCTIONS FOR CHAIN-OF-THOUGHT (CoT)]
Để đảm bảo tính logic và không bỏ sót các quy định nghiệp vụ, hãy thực hiện phân tích và trình bày lời giải của bạn theo các bước tư duy tuần tự sau:

Bước 1: Phân tích & Xác định thứ tự ưu tiên (Priority Order)
- Hãy phân tích 6 quy tắc tính toán đã cho: (1) Tính tổng tiền gốc, (2) Giảm giá sản phẩm (Product Discount), (3) Mã giảm giá (Coupon), (4) Chiết khấu thành viên (Loyalty Discount), (5) Thuế VAT, (6) Phí vận chuyển.
- Biện luận và chỉ ra thứ tự thực hiện đúng đắn nhất giữa 6 bước này để đảm bảo logic tài chính và quy định thuế.

Bước 2: Xây dựng công thức toán học chi tiết
- Với mỗi bước trong thứ tự ưu tiên đã xác định ở Bước 1, hãy viết ra công thức toán học tính toán cụ thể. Định nghĩa rõ các biến số đầu vào và đầu ra của từng bước.

Bước 3: Chạy thử bằng tay (Dry-run Simulation)
- Hãy thực hiện tính toán thủ công từng bước đối với ca kiểm thử (test case) cụ thể sau và ghi lại kết quả trung gian của từng bước:
  + Giỏ hàng gồm:
    * 2 sản phẩm A: Giá gốc 400,000 VND/sản phẩm, giảm giá trực tiếp 10%.
    * 1 sản phẩm B: Giá gốc 300,000 VND, không giảm giá.
  + Mã coupon: Giảm 50,000 VND (chỉ áp dụng cho đơn hàng có giá trị sau khi đã trừ giảm giá sản phẩm đạt tối thiểu 500,000 VND).
  + Khách hàng: Hạng Gold (giảm 5% tính trên tổng tiền sau khi trừ coupon).
  + Khoảng cách giao hàng: 12 km (phí mặc định 30,000 VND cho 10km đầu, mỗi km tiếp theo cộng 5,000 VND. Miễn phí vận chuyển nếu tổng tiền sau chiết khấu và trước thuế lớn hơn 1,000,000 VND).
  + Thuế VAT: 10% tính trên tổng tiền sau khi trừ tất cả chiết khấu.

Bước 4: Sinh mã nguồn Java (Implementation with BigDecimal)
- Viết class Java `OrderCalculator` chứa phương thức `public OrderPlacementResult calculateTotal(Order order)`.
- Ràng buộc kỹ thuật: Bắt buộc sử dụng kiểu dữ liệu `BigDecimal` với chế độ làm tròn `RoundingMode.HALF_UP` cho toàn bộ các phép tính tiền tệ để tránh sai lệch dấu phẩy động (floating-point error).
- Viết code sạch, phân tách rõ ràng các helper method tương ứng với từng bước nghiệp vụ để dễ bảo trì.

[OUTPUT FORMAT]
Hãy trình bày kết quả theo đúng 4 phần tương ứng với các bước phân tích trên.
```

---

## 3. Minh chứng chạy thực tế (Text log phản hồi của AI)

Dưới đây là toàn bộ phản hồi chi tiết từ AI khi chạy prompt trên:

***

### PHẢN HỒI CỦA AI:

Chào bạn, tôi sẽ hướng dẫn và thực hiện chi tiết từng bước phân tích nghiệp vụ, chạy thử và thiết kế mã nguồn cho bài toán tính toán khuyến mãi phức tạp trên SpeedyCart.

---

### Bước 1: Phân tích & Xác định thứ tự ưu tiên (Priority Order)

Để đảm bảo tính chính xác về mặt kế toán và thuế, thứ tự thực hiện các quy tắc tính tiền phải đi từ mức độ **sản phẩm cụ thể** đến **cấp độ đơn hàng chung**, sau đó đến các chính sách **thành viên, thuế suất** và cuối cùng là **phí dịch vụ bổ sung**. 

Thứ tự ưu tiên chính xác là:

1.  **Bước 1: Tính tổng tiền gốc (Original Subtotal):** Đây là điểm khởi đầu, tính bằng số lượng nhân với đơn giá gốc của tất cả sản phẩm.
2.  **Bước 2: Áp dụng Giảm giá trực tiếp trên sản phẩm (Product Discount):** Giảm giá sản phẩm là khuyến mãi trực tiếp tại thời điểm khách hàng xem sản phẩm. Giá trị sau khi giảm giá này được coi là "giá trị bán thực tế" của sản phẩm đó và làm căn cứ cho việc xét các điều kiện áp mã giảm giá tiếp theo.
3.  **Bước 3: Áp dụng Mã giảm giá (Coupon Code):** Coupon áp dụng trên tổng đơn hàng. Điều kiện để áp coupon phải dựa trên giá trị đơn hàng sau khi đã trừ giảm giá sản phẩm.
4.  **Bước 4: Áp dụng Chiết khấu thành viên (Loyalty Discount):** Chiết khấu thành viên được áp dụng dựa trên tổng tiền mà khách hàng phải trả sau khi đã hưởng ưu đãi coupon chung của hệ thống.
5.  **Bước 5: Kiểm tra và tính Phí vận chuyển (Shipping Fee):** Phí vận chuyển được xác định dựa trên khoảng cách địa lý và tổng tiền sau chiết khấu trước thuế (để quyết định có được miễn phí vận chuyển hay không). Việc tính phí vận chuyển độc lập với thuế VAT của sản phẩm.
6.  **Bước 6: Cộng Thuế VAT (10%):** Thuế VAT được tính trực tiếp trên tổng giá trị hàng hóa thực tế khách hàng tiêu dùng (sau khi trừ tất cả các chiết khấu sản phẩm, coupon và loyalty).
7.  **Bước 7: Tính Tổng số tiền cuối cùng (Final Total):** Tổng tiền thanh toán bằng tiền sau thuế cộng với phí vận chuyển.

---

### Bước 2: Xây dựng công thức toán học chi tiết

Ta định nghĩa các biến số và công thức tính như sau:

*   **Gọi:**
    *   $P_i$: Đơn giá gốc sản phẩm $i$.
    *   $Q_i$: Số lượng sản phẩm $i$.
    *   $D_i$: Tỉ lệ giảm giá trực tiếp của sản phẩm $i$ (ví dụ: 10% = 0.1).
*   **Công thức:**
    1.  **Tổng tiền gốc ($S_{orig}$):**
        $$S_{orig} = \sum (P_i \times Q_i)$$
    2.  **Tổng tiền sau giảm giá sản phẩm ($S_{prod\_discount}$):**
        $$S_{prod\_discount} = \sum \left[ P_i \times (1 - D_i) \times Q_i \right]$$
    3.  **Tổng tiền sau áp dụng Coupon ($S_{coupon}$):**
        *   Nếu $S_{prod\_discount} \ge MinOrderVal_{coupon}$ (Ví dụ: 500,000 VND):
            *   Trường hợp Coupon giảm theo %: $Amount_{coupon} = \min(S_{prod\_discount} \times Rate_{coupon}, MaxDiscount_{coupon})$
            *   Trường hợp Coupon giảm theo số tiền cố định: $Amount_{coupon} = FlatDiscount_{coupon}$
            *   $$S_{coupon} = S_{prod\_discount} - Amount_{coupon}$$
        *   Ngược lại: $S_{coupon} = S_{prod\_discount}$
    4.  **Tổng tiền sau chiết khấu thành viên ($S_{loyalty}$):**
        $$S_{loyalty} = S_{coupon} \times (1 - Rate_{loyalty})$$ (với Gold = 5%, Platinum = 10%)
    5.  **Thuế VAT ($T_{VAT}$):**
        $$T_{VAT} = S_{loyalty} \times 10\%$$
    6.  **Phí vận chuyển ($F_{ship}$):**
        *   Nếu $S_{loyalty} > 1,000,000$ VND: $F_{ship} = 0$
        *   Ngược lại:
            *   Nếu Khoảng cách $D \le 10$ km: $F_{ship} = 30,000$ VND
            *   Nếu Khoảng cách $D > 10$ km: $F_{ship} = 30,000 + (D - 10) \times 5,000$ VND
    7.  **Tổng số tiền cuối cùng ($Total_{final}$):**
        $$Total_{final} = S_{loyalty} + T_{VAT} + F_{ship}$$

---

### Bước 3: Chạy thử bằng tay (Dry-run Simulation)

**Thông tin đầu vào:**
*   Sản phẩm A: $P_A = 400,000$ VND, $Q_A = 2$, $D_A = 10\%$
*   Sản phẩm B: $P_B = 300,000$ VND, $Q_B = 1$, $D_B = 0\%$
*   Coupon: Giảm $50,000$ VND, điều kiện đơn hàng tối thiểu $500,000$ VND.
*   Khách hàng: Gold ($Rate_{loyalty} = 5\%$)
*   Khoảng cách: $12$ km

**Thực hiện tính toán từng bước:**

1.  **Tổng tiền gốc ($S_{orig}$):**
    $$S_{orig} = (400,000 \times 2) + (300,000 \times 1) = 800,000 + 300,000 = 1,100,000 \text{ VND}$$

2.  **Tổng tiền sau giảm giá sản phẩm ($S_{prod\_discount}$):**
    *   Sản phẩm A sau giảm giá: $400,000 \times (1 - 0.1) \times 2 = 360,000 \times 2 = 720,000 \text{ VND}$
    *   Sản phẩm B sau giảm giá: $300,000 \times (1 - 0) \times 1 = 300,000 \text{ VND}$
    $$S_{prod\_discount} = 720,000 + 300,000 = 1,020,000 \text{ VND}$$

3.  **Tổng tiền sau áp dụng Coupon ($S_{coupon}$):**
    *   Kiểm tra điều kiện: $S_{prod\_discount} = 1,020,000 \ge 500,000$ VND $\rightarrow$ Đạt yêu cầu.
    *   Áp dụng giảm giá: $Amount_{coupon} = 50,000 \text{ VND}$
    $$S_{coupon} = 1,020,000 - 50,000 = 970,000 \text{ VND}$$

4.  **Tổng tiền sau chiết khấu thành viên Gold 5% ($S_{loyalty}$):**
    *   Giảm giá thành viên: $970,000 \times 5\% = 48,500 \text{ VND}$
    $$S_{loyalty} = 970,000 - 48,500 = 921,500 \text{ VND}$$

5.  **Tính Phí vận chuyển ($F_{ship}$):**
    *   Kiểm tra điều kiện miễn phí vận chuyển: $S_{loyalty} = 921,500 \text{ VND} \le 1,000,000$ VND $\rightarrow$ Không được miễn phí.
    *   Khoảng cách $12$ km ($12 > 10$):
        $$F_{ship} = 30,000 + (12 - 10) \times 5,000 = 30,000 + 10,000 = 40,000 \text{ VND}$$

6.  **Tính Thuế VAT ($T_{VAT}$):**
    *   VAT tính 10% trên $S_{loyalty}$:
        $$T_{VAT} = 921,500 \times 10\% = 92,150 \text{ VND}$$

7.  **Tổng số tiền cuối cùng ($Total_{final}$):**
    $$Total_{final} = S_{loyalty} + T_{VAT} + F_{ship} = 921,500 + 92,150 + 40,000 = 1,053,650 \text{ VND}$$

*Kết quả dry-run cuối cùng khách hàng cần thanh toán là:* **1,053,650 VND**.

---

### Bước 4: Mã nguồn Java OrderCalculator hoàn chỉnh

Dưới đây là mã nguồn Java Spring Boot sử dụng kiểu dữ liệu `BigDecimal` để đảm bảo độ chính xác của tiền tệ:

#### 1. Các Model liên quan (Đơn giản hóa để chạy giải thuật)
```java
package com.speedycart.model;

import lombok.Builder;
import lombok.Data;
import java.math.BigDecimal;
import java.util.List;

@Data
@Builder
public class Order {
    private String customerId;
    private List<OrderItem> items;
    private Coupon coupon;
    private LoyaltyRank loyaltyRank;
    private double shippingDistanceKm;
}

@Data
@Builder
public class OrderItem {
    private String productId;
    private BigDecimal originalPrice;
    private BigDecimal discountRate; // ví dụ: 0.1 đại diện cho 10%
    private int quantity;
}

@Data
@Builder
public class Coupon {
    private String code;
    private BigDecimal discountValue; // có thể là số tiền giảm cố định
    private BigDecimal minOrderValue;  // giá trị đơn hàng tối thiểu
}

public enum LoyaltyRank {
    NORMAL, GOLD, PLATINUM
}
```

#### 2. Đối tượng chứa kết quả tính toán chi tiết
```java
package com.speedycart.dto;

import lombok.Builder;
import lombok.Data;
import java.math.BigDecimal;

@Data
@Builder
public class OrderPlacementResult {
    private BigDecimal originalSubtotal;      // Tổng tiền gốc
    private BigDecimal afterProductDiscount;   // Sau giảm giá sản phẩm
    private BigDecimal couponDiscountAmount;   // Số tiền coupon giảm
    private BigDecimal loyaltyDiscountAmount;  // Số tiền loyalty giảm
    private BigDecimal vatAmount;              // Tiền thuế VAT
    private BigDecimal shippingFee;            // Phí vận chuyển
    private BigDecimal finalTotal;             // Tổng tiền cuối cùng khách trả
}
```

#### 3. Lớp tính toán chính: `OrderCalculator.java`
```java
package com.speedycart.service;

import com.speedycart.dto.OrderPlacementResult;
import com.speedycart.model.Order;
import com.speedycart.model.OrderItem;
import com.speedycart.model.LoyaltyRank;
import org.springframework.stereotype.Service;

import java.math.BigDecimal;
import java.math.RoundingMode;

@Service
public class OrderCalculator {

    private static final BigDecimal VAT_RATE = new BigDecimal("0.10"); // Thuế VAT 10%
    private static final BigDecimal GOLD_DISCOUNT_RATE = new BigDecimal("0.05"); // Gold giảm 5%
    private static final BigDecimal PLATINUM_DISCOUNT_RATE = new BigDecimal("0.10"); // Platinum giảm 10%
    private static final BigDecimal FREE_SHIP_THRESHOLD = new BigDecimal("1000000"); // 1,000,000 VND
    
    private static final BigDecimal BASE_SHIPPING_FEE = new BigDecimal("30000"); // Phí ship cơ bản 10km
    private static final BigDecimal ADDITIONAL_SHIP_FEE_PER_KM = new BigDecimal("5000");
    private static final double BASE_SHIPPING_DISTANCE = 10.0;

    public OrderPlacementResult calculateTotal(Order order) {
        if (order == null || order.getItems() == null || order.getItems().isEmpty()) {
            throw new IllegalArgumentException("Giỏ hàng không được để trống");
        }

        // Bước 1 & 2: Tính tổng tiền gốc và tổng tiền sau giảm giá từng sản phẩm
        BigDecimal originalSubtotal = BigDecimal.ZERO;
        BigDecimal afterProductDiscount = BigDecimal.ZERO;

        for (OrderItem item : order.getItems()) {
            BigDecimal qty = new BigDecimal(item.getQuantity());
            BigDecimal itemOriginalSubtotal = item.getOriginalPrice().multiply(qty);
            originalSubtotal = originalSubtotal.add(itemOriginalSubtotal);

            // Tính tiền sản phẩm sau giảm giá trực tiếp
            BigDecimal discountMultiplier = BigDecimal.ONE.subtract(item.getDiscountRate());
            BigDecimal itemAfterDiscount = item.getOriginalPrice()
                    .multiply(discountMultiplier)
                    .multiply(qty);
            afterProductDiscount = afterProductDiscount.add(itemAfterDiscount);
        }

        // Bước 3: Áp dụng Mã giảm giá (Coupon Code)
        BigDecimal couponDiscountAmount = BigDecimal.ZERO;
        BigDecimal afterCoupon = afterProductDiscount;
        if (order.getCoupon() != null) {
            BigDecimal minOrderVal = order.getCoupon().getMinOrderValue();
            if (afterProductDiscount.compareTo(minOrderVal) >= 0) {
                couponDiscountAmount = order.getCoupon().getDiscountValue();
                // Đảm bảo không giảm quá tổng giá trị đơn hàng
                if (couponDiscountAmount.compareTo(afterCoupon) > 0) {
                    couponDiscountAmount = afterCoupon;
                }
                afterCoupon = afterCoupon.subtract(couponDiscountAmount);
            }
        }

        // Bước 4: Áp dụng Chiết khấu thành viên (Loyalty Discount)
        BigDecimal loyaltyDiscountRate = BigDecimal.ZERO;
        if (order.getLoyaltyRank() == LoyaltyRank.GOLD) {
            loyaltyDiscountRate = GOLD_DISCOUNT_RATE;
        } else if (order.getLoyaltyRank() == LoyaltyRank.PLATINUM) {
            loyaltyDiscountRate = PLATINUM_DISCOUNT_RATE;
        }

        BigDecimal loyaltyDiscountAmount = afterCoupon.multiply(loyaltyDiscountRate)
                .setScale(0, RoundingMode.HALF_UP);
        BigDecimal afterLoyalty = afterCoupon.subtract(loyaltyDiscountAmount);

        // Bước 5: Tính Phí vận chuyển (Shipping Fee)
        BigDecimal shippingFee = BigDecimal.ZERO;
        if (afterLoyalty.compareTo(FREE_SHIP_THRESHOLD) <= 0) {
            double distance = order.getShippingDistanceKm();
            if (distance <= BASE_SHIPPING_DISTANCE) {
                shippingFee = BASE_SHIPPING_FEE;
            } else {
                double excessDistance = Math.ceil(distance - BASE_SHIPPING_DISTANCE);
                BigDecimal additionalFee = new BigDecimal(excessDistance).multiply(ADDITIONAL_SHIP_FEE_PER_KM);
                shippingFee = BASE_SHIPPING_FEE.add(additionalFee);
            }
        }

        // Bước 6: Tính Thuế VAT (10% tính trên số tiền đã trừ tất cả các chiết khấu)
        BigDecimal vatAmount = afterLoyalty.multiply(VAT_RATE)
                .setScale(0, RoundingMode.HALF_UP);

        // Bước 7: Tính Tổng số tiền cuối cùng khách hàng thanh toán
        BigDecimal finalTotal = afterLoyalty.add(vatAmount).add(shippingFee);

        return OrderPlacementResult.builder()
                .originalSubtotal(originalSubtotal.setScale(0, RoundingMode.HALF_UP))
                .afterProductDiscount(afterProductDiscount.setScale(0, RoundingMode.HALF_UP))
                .couponDiscountAmount(couponDiscountAmount.setScale(0, RoundingMode.HALF_UP))
                .loyaltyDiscountAmount(loyaltyDiscountAmount.setScale(0, RoundingMode.HALF_UP))
                .vatAmount(vatAmount)
                .shippingFee(shippingFee.setScale(0, RoundingMode.HALF_UP))
                .finalTotal(finalTotal.setScale(0, RoundingMode.HALF_UP))
                .build();
    }
}
```

***
*(Kết thúc phản hồi từ AI)*

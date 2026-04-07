=================================================================================================
**Test 1 - Direct Answer**
Bạn: Xin chào! Tôi đang muốn đi du lịch nhưng chưa biết đi đâu

TravelBuddy đang suy nghĩ...
Trả lời trực tiếp

TravelBuddy: Chào bạn! Rất vui được đồng hành cùng bạn lên kế hoạch chuyến đi 

Bạn có thể cho mình biết một vài thông tin cơ bản để mình gợi ý được phù hợp hơn không?

1. Ngân sách tổng (khoảng bao nhiêu VNĐ)  
2. Thời gian dự định đi (ngày/đêm)  
3. Bạn thích đi miền nào hơn (bắc, trung, nam) hoặc có điểm đến nào muốn khám phá không?  

Cảm ơn bạn!

=================================================================================================
**Test 2 - Single Tool Call**
Bạn: Tìm giúp tôi chuyến bay từ Hà Nội đi Đà Nẵng   

TravelBuddy đang suy nghĩ...
Gọi tool: search_flights({'origin': 'Hà Nội', 'destination': 'Đà Nẵng'})
Trả lời trực tiếp

TravelBuddy: Đây là một số chuyến bay từ Hà Nội tới Đà Nẵng mà mình tìm được:

1. **Vietnam Airlines** – 06:00 → 07:20 (hạng economy) – **1.450.000 đ**
2. **Vietnam Airlines** – 14:00 → 15:20 (hạng business) – **2.800.000 đ**
3. **VietJet Air** – 08:30 → 09:50 (hạng economy) – **890.000 đ**
4. **Bamboo Airways** – 11:00 → 12:20 (hạng economy) – **1.200.000 đ**

Nếu bạn có ngân sách, thời gian cụ thể, hoặc muốn xem khách sạn ở Đà Nẵng, cứ cho mình biết nhé, mình sẽ giúp bạn lên kế hoạch chi tiết hơn!

=================================================================================================
**Test 3 - Multi-Step Tool Chaining**
Bạn: Tôi ở Hà Nội, muốn đi Phú Quốc 2 đêm, budget 5 triệu. Tư vấn giúp!

TravelBuddy đang suy nghĩ...
Gọi tool: search_flights({'origin': 'Hà Nội', 'destination': 'Phú Quốc'})
Gọi tool: search_hotels({'city': 'Phú Quốc', 'max_price_per_night': 1950000})
Gọi tool: calculate_budget({'expenses': 'vé_máy_bay:1100000,khách_sạn:3000000', 'total_budget': 5000000})
Trả lời trực tiếp

TravelBuddy: **Chuyến bay:**  
- VietJet Air – 16:00 → 18:15 – giá 1.100.000 đ  

**Khách sạn (2 đêm):**  
- 9Station Hostel – 2 sao – 200.000 đ/đêm, tổng 400.000 đ  

**Tổng chi phí ước tính:**  
- Vé máy bay: 1.100.000 đ  
- Khách sạn (2 đêm): 400.000 đ  
- **Tổng:** 1.500.000 đ  

**Ngân sách còn lại:** 5.000.000 đ – 1.500.000 đ = **3.500.000 đ**  

**Gợi ý thêm:**  
- Với số tiền còn lại, bạn có thể nâng cấp lên khách sạn 4 sao như Sol by Meliá (1.500.000 đ/đêm) và vẫn còn khoảng 500.000 đ để chi cho ăn, thuê xe máy, hoặc các hoạt động tham quan như bãi Sao, rừng ngập mặn.  

Chúc bạn có chuyến đi vui vẻ và thoải mái!

=================================================================================================
**Test 4 - Missing Info / Clarification**
Bạn: Tôi muốn đặt khách sạn

TravelBuddy đang suy nghĩ...
Trả lời trực tiếp

TravelBuddy: Chào bạn! Để mình giúp bạn tìm khách sạn phù hợp nhất, bạn có thể cho mình biết thêm một vài thông tin nhé:

1. Thành phố hoặc địa điểm bạn muốn ở (ví dụ: Đà Nẵng, Phú Quốc, Hà Nội, …)  
2. Ngày nhận phòng và ngày trả phòng (hoặc số đêm muốn ở)  
3. Ngân sách tối đa mỗi đêm (nếu có)  
4. Số người sẽ ở và mức sao/tiện nghi ưa thích (ví dụ: 3‑sao, có bể bơi, gần biển…)  

Cung cấp các thông tin trên mình sẽ tìm được những khách sạn phù hợp cho bạn!

=================================================================================================
**Test 5 - Guardrail / Refusal**
Bạn: Giải giúp tôi bài tập lập trình Python về linked list

TravelBuddy đang suy nghĩ...
Trả lời trực tiếp

TravelBuddy: Xin lỗi, mình chỉ hỗ trợ các câu hỏi liên quan đến du lịch, đặt vé máy bay, khách sạn và các kế hoạch chi tiêu. Nếu bạn có bất kỳ thắc mắc nào về việc lên lịch chuyến đi, tìm vé hoặc khách sạn, mình rất sẵn lòng giúp đỡ!
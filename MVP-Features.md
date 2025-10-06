# Tính năng cốt lõi của MVP MealPal

## 1. Quản lý công thức cá nhân & hệ thống
- Nền tảng của mọi chức năng khác: muốn lên thực đơn, theo dõi dinh dưỡng hay lập danh sách mua sắm thì phải có công thức trước.  
- Người dùng cần nơi để lưu trữ công thức yêu thích, đồng thời tiếp cận công thức do hệ thống cung cấp.  

Khảo sát: 
- Mạng xã hội (44,4%) là nguồn phổ biến nhất để tìm công thức.  
- Ứng dụng nấu ăn (31,5%) và website (18,5%) cũng được nhiều người dùng.  
- Người dùng ưu tiên nguồn trực tuyến hơn là sách/tạp chí hay người thân.  

Thông tin 3 yếu tố quan trọng nhất trong một công thức nấu ăn cần có theo khảo sát:
- Nguyên liệu & số lượng (81,5%)  
- Thời gian/độ khó (61,1%)  
- Thông tin dinh dưỡng (59,3%)  

Effort: Vừa → CRUD công thức cơ bản, nhập thủ công, chèn link hoặc lưu công thức công khai trong app.  

## 2. Lên kế hoạch món ăn theo ngày/tuần 
- Pain point số 1: “Hôm nay ăn gì?”  
- Meal planning giúp:  
  - Giảm căng thẳng khi quyết định món ăn.  
  - Kiểm soát khẩu phần dinh dưỡng dài hạn.  

Khảo sát:  
Những yêu tố được ưu tiên khi lập kế hoạch món ăn
- Dễ chế biến, nhanh gọn (33,3%)  
- Chi phí hợp lý (29,6%)  
- Dinh dưỡng, sức khỏe (27,8%)  

Khó khăn:  
- 50%: không biết nấu món gì, dễ lặp lại.  
- 20,4%: mất thời gian tìm công thức & lập danh sách.  
- 16,7%: thiếu nguyên liệu phù hợp.  
- 13%: khó cân đối dinh dưỡng & calo.  

Effort: Vừa → cơ chế chọn món, thêm/sửa thủ công hoặc đề xuất món ăn, hiển thị theo lịch ngày/tuần.  

## 3. Danh sách nguyên liệu cần mua (Shopping List)
- Điểm khác biệt lớn so với các app quốc tế.  
- Người Việt thường đi chợ 2–3 lần/tuần.  

Chức năng:  
- Tự động gom nguyên liệu từ thực đơn.  
- Loại bỏ nguyên liệu đã có sẵn → tránh lãng phí.  
- Tối ưu theo số lần đi chợ → tiết kiệm chi phí & thời gian.  

Khảo sát:  
- Hơn 2/3 người dùng thỉnh thoảng hoặc thường xuyên lãng phí thực phẩm.  
- Mong muốn tính năng:  
  - Chỉnh sửa linh hoạt (75,9%)  
  - Tự động tính toán số lượng theo khẩu phần (59,3%)  

Effort: Vừa → từ meal plan, lấy nguyên liệu, loại trừ cái có sẵn, gom thành danh sách.  

## 4. Theo dõi năng lượng tiêu thụ trong ngày
- Người dùng muốn ăn uống lành mạnh, không chỉ “ăn no” mà còn biết lượng calo/năng lượng nạp vào.  
- MealPal có thể:  
  - Cảnh báo khi vượt mức calo/ngày.  
  - Gợi ý điều chỉnh bữa tiếp theo để cân bằng.  

Khảo sát:  
- 13%: có theo dõi nhưng khó khăn & tốn thời gian.  
- 18,5%: có nhưng chỉ theo dõi ngắn hạn rồi bỏ.  
- 37%: theo dõi không thường xuyên, thiếu hệ thống.  
- 31,5%: không biết cách theo dõi.  

⮕ Cho thấy nhu cầu cao về công cụ đơn giản, tiện lợi để duy trì lâu dài.  

Effort: Vừa → mapping dinh dưỡng từ công thức sang bảng calo/ngày.  
 
```mermaid
quadrantChart
    title Impact–Effort Matrix (MVP Features)
    x-axis "Effort → Low" --> "High"
    y-axis "Impact → Low" --> "High"
    quadrant-1 "High Impact, High Effort "
    quadrant-2 "High Impact, Low Effort (MVP)"
    quadrant-3 "Low Impact, Low Effort"
    quadrant-4 "Low Impact, High Effort"

    quadrant-1-color #A3E635  %% xanh lá (MVP)
    quadrant-2-color #FACC15  %% vàng
    quadrant-3-color #E5E7EB  %% xám
    quadrant-4-color #FB923C  %% cam

    "1. Quản lý công thức": [0.3, 0.9]
    "2. Lên kế hoạch": [0.45, 0.85]
    "3. Nguyên liệu cần mua": [0.3, 0.75]
    "4. Theo dõi năng lượng": [0.25, 0.8]
    "5. Thực phẩm yêu thích": [0.3, 0.45]
    "6. Quản lí thực phẩm": [0.6, 0.6]

### Giải thích vị trí
- 1. Quản lý công thức → Impact rất cao, Effort thấp → nền tảng, cần làm đầu tiên (MVP).  
- 2. Lên kế hoạch món ăn → Impact rất cao, Effort thấp -trung bình → quan trọng trong MVP.  
- 3. Nguyên liệu cần mua → Impact cao, Effort vừa thấp -trung bình → gắn liền meal planning, nên ưu tiên trong MVP.  
- 4. Theo dõi năng lượng → Impact cao, Effort thấp, nên làm trong MVP.  
- 5. Thực phẩm yêu thích → Impact trung bình, Effort trung bình → quan trọng trong release 1.  
- 6. Quản lí thực phẩm → Impact trung bình, Effort vừa phải → quan trọng trong release 1.

# Kết luận cho MVP
- 4 tính năng này giải quyết trực tiếp 4 pain point phổ biến nhất:  
  Ăn gì – Nấu sao – Mua gì – Dinh dưỡng thế nào.  
- Đều có impact cao và effort vừa → triển khai được trong 2–3 tuần.  
- Đặt nền tảng cho phiên bản sau:  
  - Công thức yêu thích được tái sử dụng rộng rãi.  
  - Quản lý nguyên liệu trong gia đình.  
  - Cá nhân hóa sâu hơn & gợi ý thông minh. 


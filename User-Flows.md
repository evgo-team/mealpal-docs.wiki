Phần User Flows mô tả các luồng thao tác chính của người dùng trong ứng dụng MealPal, từ khi bắt đầu sử dụng cho đến khi hoàn thành các tác vụ quan trọng như lập kế hoạch bữa ăn, quản lý nguyên liệu, hoặc theo dõi dinh dưỡng.

Mục tiêu của các user flows là giúp nhóm phát triển:
* Hiểu rõ hành trình người dùng (user journey) trong từng tính năng.
* Xác định điểm chạm (touchpoints) giữa người dùng và hệ thống.
* Phát hiện sớm các bước có thể gây gián đoạn hoặc dư thừa thao tác.
* Từ đó, tối ưu hóa trải nghiệm người dùng (UX) và đảm bảo logic vận hành nhất quán với backend workflows đã định nghĩa trong tài liệu kỹ thuật.

# 1. User Flow: Lên kế hoạch bữa ăn (meal planning)
## 🎯Mục tiêu
Giúp người dùng tạo, xem và quản lý kế hoạch bữa ăn hàng tuần,
hỗ trợ tiết kiệm thời gian, tránh lãng phí và đảm bảo cân bằng dinh dưỡng.

## 🖼️Sơ đồ luồng

<p align="center">
  <img src="https://github.com/user-attachments/assets/fc9127c3-61a3-4697-a5ea-ba113cffaf3d"
       alt="Shopping List Flow"
       width="800"
       style="border-radius:12px; display:block; margin:auto;"/>
  <br/>
  <em style="color:#555;">Hình 1. User Flow – Meal Planning</em>
</p>


## 🧩Mô tả luồng
**a. Bắt đầu đăng nhập/đăng ký**

* Người dùng mở ứng dụng và đăng nhập/đăng ký.
* Nếu đã đăng nhập trước đó, hệ thống tự động chuyển đến màn hình chính (Home Screen).

**b. Điều hướng đến “Meal Plan”**

Từ trang chủ, người dùng chọn trang Meal Plan để bắt đầu lập kế hoạch.

**c. Tạo kế hoạch mới**

Người dùng có muốn tạo kế hoạch bữa ăn mới không?

* Nếu có → Đến bước tiếp theo, người dùng điền thông tin cơ bản.
* Nếu không → Hiển thị kế hoạch hiện tại và biểu đồ dinh dưỡng.

**d. Nhập thông tin cơ bản**

Người dùng điền:
* Số khẩu phần (servings).
* Chế độ ăn (Eat Clean, Keto, Ăn chay, …).
* Mục tiêu calories (nếu có).

**e. Chọn phương thức tạo kế hoạch**

Người dùng có muốn hệ thống tự động gợi ý món ăn hay không?

* Nếu có: Hệ thống tự động tạo kế hoạch cho bữa ăn dựa trên nguyên liệu còn lại, sở thích, khẩu phần, và tránh trùng món.
* Nếu không: Người dùng tự chọn công thức (recipe) cho từng bữa.

**f. Sinh kế hoạch bữa ăn hàng tuần**

* Hệ thống hiển thị bản preview cho 7 ngày (Thứ 2 → Chủ nhật) gồm sáng – trưa – tối.
* Tổng calories và macro (Protein / Carb / Fat) được tính tự động.

**g. Chỉnh sửa & Cá nhân hóa**

Người dùng có thể:
* Thay đổi món ăn.
* Điều chỉnh khẩu phần.

→ Hệ thống cập nhật lại thông tin dinh dưỡng ngay lập tức.

**h. Lưu & Sinh Shopping List**

Sau khi điều chỉnh bữa ăn xong, người dùng chọn Lưu kế hoạch (Save), hệ thống sẽ:
* Lưu Meal Plan vào cơ sở dữ liệu.
* Tự động tạo Shopping List tương ứng (đã tính theo khẩu phần).
* Cho phép xác nhận đã mua hàng hoặc thêm nguyên liệu vào Pantry.

**i. Xem biểu đồ dinh dưỡng**

Hệ thống thị biểu đồ tổng hợp dinh dưỡng theo ngày / tuần, gồm:
* Tổng calories.
* Tỷ lệ Protein / Carb / Fat.
* Cảnh báo vượt hoặc thiếu so với mục tiêu (over/under target).

**k. Kết thúc luồng**

Meal Plan được lưu thành công → người dùng có thể xem lại hoặc chỉnh sửa bất kỳ lúc nào.

# 2. User Flow: Tính calo theo ngày / tuần

## 🎯Mục tiêu
Giúp người dùng theo dõi dinh dưỡng và đảm bảo người dùng đạt được mục tiêu calo và macro đã đặt ra.

## 🖼️Sơ đồ luồng
<p align="center">
  <img src="https://i.pinimg.com/736x/f3/65/6b/f3656be14f986970a95e41859b7b7f50.jpg"
       alt="calorie calculator Flow"
       width="800"
       style="border-radius:12px; display:block; margin:auto;"/>
  <br/>
  <em style="color:#555;">Hình 2. User Flow – Calorie Calculator</em>
</p>

## 🧩Mô tả luồng

**Tiền đề: Thiết lập mục tiêu và kế hoạch**

1. **User Action**: Người dùng cần đăng nhập và cập nhật **Hồ sơ** để thiết lập các thông số quan trọng như mục tiêu **Calo** và các tùy chọn cá nhân.  
   **System Response**: Hệ thống lưu trữ mục tiêu calo này (ví dụ: `2000 kcal/ngày`) để sử dụng làm cơ sở so sánh.

2. **User Action**: Người dùng tạo một **Kế hoạch bữa ăn hàng tuần**, chọn các công thức cụ thể cho các bữa ăn (ví dụ: sáng, trưa, tối).  
   **System Response**: Hệ thống ghi nhận **Kế hoạch bữa ăn**, trong đó **Calo** mặc định thường được chia theo tỷ lệ `30% / 40% / 30%` (bữa sáng / bữa trưa / bữa tối).

---

**Luồng tính toán và hiển thị**

3. **User Action**: Người dùng truy cập màn hình hoặc tab **Theo dõi dinh dưỡng** (*Nutrition Tracking*).  
   **System Response**: Hệ thống **Backend (BE)** tính toán tổng hợp dinh dưỡng cho khoảng thời gian yêu cầu (ngày hoặc tuần).

4. **System Response**: **BE** thực hiện phép tính cốt lõi:  
   - Tính tổng **Macro** (*Protein, Carb, Fat*) và **Calo** bằng cách nhân các mục trong **Meal Plan (MealPlanItems)** với dữ liệu dinh dưỡng của từng **Recipe.nutrition**.  
   - Kết quả được tổng hợp theo **ngày** và **tuần**.

5. **System Response**: Sau khi tính toán tổng **Calo** theo ngày/tuần, **BE** so sánh tổng số này với **mục tiêu Calo** đã được thiết lập.

6. **System Response (Cảnh báo)**: Hệ thống áp dụng **Quy tắc kinh doanh** để kiểm tra độ lệch so với mục tiêu:  
   - Nếu tổng **Calo** vượt quá **115%** mục tiêu → gắn cờ `flag over_target`  
   - Nếu tổng **Calo** thấp hơn **85%** mục tiêu → gắn cờ `flag under_target`

7. **System Response (Render Output)**: **Frontend (FE)** nhận dữ liệu đã được tính toán, bao gồm cả các cờ cảnh báo.  
   - **FE** hiển thị kết quả dưới dạng **biểu đồ** hoặc **bảng**, cho phép người dùng trực quan theo dõi liệu họ đã đạt được mục tiêu **Calo/Macro** của mình hay chưa.


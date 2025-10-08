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
  <img src="https://github.com/user-attachments/assets/f38827bb-55fc-4dae-96fc-91269e543ebc"
       alt="Shopping List Flow"
       width="800"
       style="border-radius:12px; display:block; margin:auto;"/>
  <br/>
  <em style="color:#555;">Hình 1. User Flow – Meal Planning</em>
</p>


## 🧩Mô tả luồng
**a. Đăng nhập / Bắt đầu**

* Người dùng mở ứng dụng và đăng nhập.
* Nếu đã đăng nhập trước đó, hệ thống tự động chuyển đến màn hình chính (Home Screen).

**b. Điều hướng đến “Meal Plan”**

Từ trang chủ, người dùng chọn trang Meal Plan để bắt đầu lập kế hoạch.

**c. Tạo kế hoạch mới**

Người dùng có muốn tạo kế hoạch bữa ăn mới không?

* ✅ Nếu có → Đến bước tiếp theo, người dùng điền thông tin cơ bản.
* ❌ Nếu không → Hiển thị kế hoạch hiện tại và biểu đồ dinh dưỡng.

**d. Nhập thông tin cơ bản**

Người dùng điền:
* Số khẩu phần (servings).
* Chế độ ăn (Eat Clean, Keto, Ăn chay, …).
* Mục tiêu calories (nếu có).

**e. Chọn phương thức tạo kế hoạch**

Người dùng có muốn hệ thống tự động gợi ý món ăn hay không?

* ✅ Nếu có: Hệ thống tự động tạo kế hoạch cho bữa ăn dựa trên nguyên liệu còn lại, sở thích, khẩu phần, và tránh trùng món.
* ❌ Nếu không: Người dùng tự chọn công thức (recipe) cho từng bữa.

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
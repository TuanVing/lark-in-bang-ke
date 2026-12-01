# Tiện ích "In bảng kê" cho Lark Base

Tiện ích là một file duy nhất `index.html`. File này chỉ chứa giao diện và cách dựng bản in, **không chứa dữ liệu hay tên người**. Dữ liệu được đọc trực tiếp từ Base khi bạn mở tiện ích trong Lark.

---

## Bước 1. Đưa file lên mạng (miễn phí, làm một lần, khoảng 10 phút)

Cách dưới đây dùng **GitHub Pages**.

1. Vào https://github.com/signup để tạo tài khoản. Nếu đã có tài khoản thì đăng nhập.
2. Bấm **+** (góc trên bên phải) → **New repository**.
   - Repository name: `lark-in-bang-ke`
   - Chọn **Public** (gói miễn phí chỉ cho bật Pages với repo Public; file không chứa dữ liệu nên an toàn).
   - Bấm **Create repository**.
3. Trong repo vừa tạo, bấm **uploading an existing file** → kéo file `index.html` vào → bấm **Commit changes**.
4. Vào **Settings** → **Pages** (menu bên trái):
   - Source: **Deploy from a branch**
   - Branch: **main**, thư mục **/(root)** → **Save**.
5. Chờ 1–2 phút rồi tải lại trang **Settings → Pages**. Đường link sẽ hiện ra, dạng:
   `https://<tên-tài-khoản>.github.io/lark-in-bang-ke/`
6. Kiểm tra nhanh: mở đường link đó bằng trình duyệt. Thấy khung "In bảng kê" với dòng "Chế độ xem thử… dữ liệu mẫu" là đã đúng.

> Cách khác: Cloudflare Pages (https://pages.cloudflare.com) → Create → Upload assets → kéo thư mục chứa `index.html`.

---

## Bước 2. Thêm tiện ích vào Lark Base

1. Mở Base **2. PHÒNG HCNS** → bảng **Điểm danh part-time**.
2. Bấm biểu tượng **Base extensions** (hình mảnh ghép, thanh trên cùng).
3. Bấm **Customize** (góc dưới khung) → **New extension**, hoặc **Add custom extension**.
4. Điền:
   - Tên: `In bảng kê`
   - URL: đường link ở Bước 1
5. Lưu lại và mở tiện ích. Tiện ích tự nhận bảng và view **Bảng kê thanh toán**.
6. Muốn đồng nghiệp cùng dùng: bấm **Publish** trên tiện ích. Có thể cần quản trị viên Lark duyệt.

---

## Cách dùng mỗi kỳ

1. Mở tiện ích **In bảng kê**.
2. Chọn kỳ: bấm **Tháng trước** / **Tháng này**, hoặc nhập **Từ ngày – Đến ngày**.
3. Đối chiếu nhanh **Số dòng** và **Tổng thành tiền**.
4. Bấm **Xem trước và in**. Một tab mới hiện bản in A4 → bấm **In / Lưu PDF**.
   - Trong hộp thoại in: chọn khổ **A4**, bỏ dấu tích **Headers and footers**.

### Thiết lập một lần (tự lưu vào Base)
- Tiêu đề, tên công ty, dòng phụ, logo.
- Cột tính tổng, cột tiền để đọc bằng chữ, cột STT, khổ ngang/dọc, cỡ chữ.
- Người ký: chức danh và họ tên. Thêm hoặc xóa tùy ý.
- Nơi lập (in ra "Hà Nội, ngày … tháng … năm …").

### Cột in ra và tính tổng
Mục **Bảng số liệu** liệt kê mọi trường trong view, mỗi trường có:
- Ô **In**: tích để đưa cột vào bản in.
- Ô **Tổng** (chỉ có ở cột số): tích để in tổng cột đó ở dòng TỔNG CỘNG.

**Số tiền bằng chữ** đọc theo cột tiền được tích Tổng (ví dụ Thành tiền). Cột STT, số tiền bằng chữ và cột ngày giờ chỉ in giờ luôn bật. Lựa chọn được lưu trong Base. Thứ tự cột theo thứ tự trong view **Bảng kê thanh toán**; muốn đổi thứ tự thì kéo cột trong view.

### Muốn chỉnh độ rộng cột?
Mặc định, bản in chia độ rộng các cột **theo đúng tỷ lệ độ rộng cột trong view** (mục "Độ rộng cột" trong tiện ích: *Theo độ rộng cột trong view Lark*).
1. Trong view **Bảng kê thanh toán**, rê chuột vào mép phải tiêu đề cột rồi kéo cho rộng hoặc hẹp.
2. Trong tiện ích, bấm **Tải lại dữ liệu** rồi **Xem trước và in**.

Chọn *Tự động theo nội dung* nếu muốn trình duyệt tự chia cột.

---

## Nếu gặp lỗi

| Hiện tượng | Cách xử lý |
|---|---|
| Bấm "Xem trước và in" không mở tab mới | Dùng liên kết **Tải file bản in (.html)** hiện ra ở cuối khung, mở file đó bằng Chrome rồi in. |
| Báo "Chế độ xem thử… dữ liệu mẫu" khi đang ở trong Lark | Đóng rồi mở lại tiện ích. Kiểm tra URL đã đúng và có `https://`. |
| Số dòng = 0 | Kiểm tra kỳ đã chọn, hoặc chọn **Không lọc**. Kiểm tra "Lọc theo trường ngày" đang là **Ngày**. |
| Cập nhật tiện ích | Tải file `index.html` mới lên repo GitHub (ghi đè). Khoảng 1 phút sau, đóng và mở lại tiện ích. |

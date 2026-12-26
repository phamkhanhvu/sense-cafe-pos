# Sense Cafe POS

Phần mềm quản lý & tính tiền cho Sense coffee & acoustic (304 Hai Bà Trưng, P.6, Đà Lạt).

- `index.html`: toàn bộ ứng dụng (một file HTML, bản v7). Đang chạy dưới dạng Claude Artifact với database có sẵn.
- Chạy cục bộ: mở `index.html` bằng trình duyệt; khi không có database, dữ liệu lưu trong localStorage (`bangramon-v3`).
- Chức năng: sơ đồ bàn, gọi món, bếp/quầy, tính tiền + VietQR, khuyến mãi, kho & công thức, khách thân thiết, đêm nhạc, đặt bàn, chấm công, báo cáo.
- Lưu ý: PIN nhân viên lưu dạng văn bản thường, chưa phải bảo mật thực sự.

## Triển khai (sensegroup.vn/pos, Vibe Host, từ 20/12/2026)
- Repo này là nguồn duy nhất của giao diện POS. Push vào nhánh `main` là sensegroup.vn/pos tự cập nhật trong vài giây (webhook `https://sensegroup.vn/hooks/github`; không có webhook thì máy chủ tự kéo mỗi 10 phút).
- Máy chủ là dự án Vibe Host `hiephoi-hoa-festival` (`server.js` + `sense.js`): chỉ phát `index.html` của repo này; API dữ liệu (`/pos/api.php`), SePay và mật khẩu vào trang (`POS_AUTH`) nằm trong `sense.js`, dữ liệu lưu PostgreSQL.
- `khach.html` là trang cho khách (công khai, không cần mật khẩu) ở `https://sensegroup.vn/sensecafe/diem`: khách nhập số điện thoại để xem điểm tích luỹ và xem lịch diễn 7 ngày tới. Mã QR của trang in ở cuối hoá đơn. Dữ liệu lấy qua `lich.json` và `tra` do `sense.js` trả (chỉ trả số điểm, có giới hạn số lần tra). Bật/tắt in QR và hiện tên người diễn trong POS: Khách hàng → Tích điểm.
- Kiểm tra bản đang chạy: mở `https://sensegroup.vn/pos/__ver` (hiện mã commit, không cần mật khẩu).
- `api.php`, `sepay.php`, `.htaccess` là bản cho hosting PHP/MySQL cũ (Mắt Bão), không còn dùng. Bản cũ cho Claude artifact nằm ở `claude-artifact/`.

## Sơ đồ đặt bàn

Mục "Sơ đồ đặt bàn" (Quản lý, Thu ngân, Phục vụ) vẽ lại sơ đồ quán và tô đỏ bàn có lượt đặt trong ngày (trạng thái Đang chờ hoặc Đã đến), kèm tên khách, số khách, giờ và số điện thoại. Dữ liệu lấy từ mục "Nhạc & đặt bàn", không nhập riêng.

- Có hai bố cục cùng một thứ tự bàn: `FLOOR` (bản ngang, khung 1000 x 800) cho màn hình rộng từ khoảng 815px, và `FLOOR_P` (bản dọc, khung 1000 x 1650) cho điện thoại, ô bàn hẹp và cao để cả sơ đồ vừa bề ngang màn hình. Xoay ngang điện thoại thì tự chuyển sang bản ngang. Dời hay thêm bàn thì sửa ở cả hai hằng này trong `index.html` (nhãn bàn, x, y, rộng, cao).
- Ở bản dọc, tên khách dài được rút gọn trên ô ("Chị Nguyễn Thị Thanh Hương" thành "Chị Hương"), số điện thoại ngắt hai dòng; bấm vào bàn vẫn thấy tên đầy đủ.
- Ô trên sơ đồ khớp với bàn trong POS theo số bàn ("01" và "1" là một). Bàn ghép "5+" tính vào ô bàn 5; riêng "30+" có ô riêng. Hai bàn trùng số thì lấy bàn không thuộc khu sân, mang về.
- Lượt đặt chưa xếp bàn hoặc đặt ở bàn không có trên sơ đồ được liệt kê bên dưới sơ đồ.

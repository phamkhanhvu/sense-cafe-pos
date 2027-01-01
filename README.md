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

## Một lần thu = một hoá đơn (27/12/2026)
- Mã hoá đơn được tính từ chính các món đang thu (`billIdOf`), nên bấm "Đã nhận tiền mặt" nhiều lần, mạng chậm, hay hai máy cùng bấm vẫn chỉ ra một hoá đơn. Kho và điểm khách chỉ trừ/cộng ở lần đầu (claim `pay_<mã>`).
- Trong lúc một bàn đang được thu, các lần bấm thêm trên cùng máy bị bỏ qua (`paying`).
- `fixDup1226()` là đoạn sửa một lần cho lỗi tối 26/12/2026 (bàn 3+ lúc 21:31 bị ghi 5 hoá đơn tiền mặt cho một lần thu 540.000đ): giữ 1 hoá đơn, đánh dấu huỷ các hoá đơn ghi trùng (không xoá hẳn), hoàn kho, hoàn điểm, và nếu ca đã đóng thì trừ phần ghi trùng khỏi số đã chốt của ca. Chạy một lần trên máy đầu tiên mở POS; bỏ đoạn này được sau 10/01/2027.

## Kiểm tiền đầu ca (27/12/2026)
- Quy ước: tiền đếm lúc chốt ca = tiền đầu ca của ca mở kế tiếp, kể cả qua ngày (chốt tối hôm trước, mở ca hôm sau).
- Form mở ca có ô "Kiểm tiền đầu ca": hiện số chốt ca trước, nhân viên tự nhập số đếm được (không điền sẵn). Khớp thì viền xanh, lệch thì cả ô tô đỏ ngay và phải ghi lý do mới mở được ca.
- Ca lưu `prevClosing`, `prevShiftId`, `prevClosedAt`, `prevClosedBy`, `prevDay`, `openingNote`. Ca mở trước khi có mục này (không có `prevClosing`) được so lại với ca đóng liền trước (`openCheck`).
- Chỗ hiện đỏ: thẻ Ca làm việc (mọi máy), dòng ca đã đóng trong ngày, bảng Sửa tiền đầu ca, và cột Đầu ca ở Báo cáo → Đối chiếu tiền két từng ngày (kèm dòng đếm số ca lệch, có trong file CSV).
- `S.recent` giữ các ca đã đóng trong 62 ngày để tìm ca liền trước; `S.shifts` vẫn chỉ gồm ca hôm nay và ca đang mở. Ca bù (`manual`) không kiểm.
- `render.after`: các hàm chạy lại sau mỗi lần vẽ màn hình, để ô kiểm giữ đúng trạng thái khi dữ liệu khác thay đổi.

## Đổi phiếu giữa năm loại (27/12/2026)
- Nút "Đổi phiếu" trên từng dòng món của bàn, chỉ Quản lý (tài khoản Dream) thấy (`changeTicket`).
- Năm loại đổi qua lại được với nhau, chiều nào cũng được: Phiếu nước, Phiếu nước + bánh, Phiếu nước + hạt, Phiếu trẻ em, Phiếu nước thêm. Loại phiếu nhận theo tên món (`ticketKey`), bỏ qua dấu, khoảng trắng và dấu "+".
- Giữ món nước và nóng/đá, đổi sang phiếu có bánh thì chọn loại bánh, giá tính lại theo menu hiện tại; bàn có nhiều phiếu thì chọn số phiếu cần đổi.
- Đổi sang phiếu có bánh hoặc hạt khi món đã gửi quầy: thông báo nhắc báo quầy mang bánh/hạt ra.

## Phiếu chi: tên, số lượng, loại chi, giá tiền, có tốn tiền két hay không (27/12/2026)
- Form Phiếu chi (Ca & thu chi) nhập theo thứ tự: Tên, Số lượng (chữ tự do, vd "2 bịch", có thể bỏ trống), Loại chi, Giá tiền (tổng đã trả), rồi bắt buộc chọn "Chi tốn tiền từ két" hay "Chi không tốn tiền két".
- Phiếu lưu thêm `name`, `qty`, `till`; `note` = tên (số lượng) để báo cáo và CSV cũ vẫn đọc được.
- Từ két: gắn vào ca đang mở (`shiftId`) nên trừ vào tiền phải có trong két; chưa mở ca thì không cho lưu. Không tốn tiền két: `shiftId` rỗng, không trừ két, giá tiền có thể để trống (0đ); không cộng vào tổng chi của ngày, báo cáo và lời lỗ tháng (sửa 28/12, `expFree`); vẫn hiện trong danh sách.
- Danh sách phiếu chi: dòng trên là tên · số lượng và giá tiền, dòng dưới là loại chi, giờ, người ghi, nhãn "Từ két" hoặc "Không trừ két" (`expTill`; phiếu cũ suy ra từ việc có gắn ca hay không). Ô "Đã chi" tách hai phần khi có phiếu không trừ két.

## Lời lỗ tháng (28/12/2026)
- Báo cáo → chọn "Tháng này", "Tháng trước" hoặc xem theo tháng: thẻ "Lời lỗ tháng" ngay dưới hàng số tổng, chỉ Quản lý thấy (`plCard`, `monthPL`).
- Lời lỗ = doanh thu − (nhân sự + band + mặt bằng + điện + nước + mạng + chi phí cố định khác + phiếu chi khác).
  - Nhân sự: mỗi người mỗi ngày có tên trong Lịch làm (`rota`) là 1 ca × 180.000đ (`PAY_SHIFT`); một người xếp hai vai cùng ngày vẫn là 1 ca; ngày "Quán nghỉ" không tính.
  - Band: mỗi người mỗi đêm có tên trong Lịch band diễn (`bandrota`) × 350.000đ (`PAY_BAND`).
  - Mạng 1.000.000đ (`FIX_NET`) và mặt bằng 15.000.000đ (`FIX_RENT`) cố định mỗi tháng, sửa riêng từng tháng được.
  - Điện, nước và chi phí cố định khác: Quản lý nhập cho từng tháng qua nút "Nhập điện, nước tháng …" (lưu ở `monthcosts/<năm-tháng>`). Chưa nhập điện/nước thì lấy theo phiếu chi cùng loại, không có thì báo "chưa nhập".
  - Phiếu chi loại Trả band nhạc, Tiền mạng, Tiền điện, Tiền nước không cộng vào "Phiếu chi khác" vì đã có dòng riêng (tránh tính hai lần).
- Tháng chưa hết: doanh thu, lịch làm, lịch diễn, phiếu chi tính đến hôm nay; các khoản cố định tính cả tháng.

## Bếp & pha chế: hai nút trên từng món (28/12/2026)
- Món mới: dòng trắng. Bếp làm xong bấm "Cần bưng món": món thành `done`, dòng xanh lá; bấm lại thì trở về trắng.
- Phục vụ bưng ra rồi bấm "Xong món": món thành `served` và rời màn hình bếp. Món còn trắng thì nút này bị khoá.
- Phiếu từ hai món: nút cuối là "Cần bưng cả phiếu", khi cả phiếu đã xanh thì đổi thành "Xong cả phiếu".
- Phiếu còn món trắng xếp trước, phiếu đã xanh hết xếp sau.

## Sửa tiền cuối ca (28/12/2026)
- Quản lý sửa tiền đếm cuối ca của ca đã đóng ở Báo cáo → Đối chiếu tiền két ("Sửa cuối ca") hoặc Ca & thu chi ("Sửa tiền cuối ca"). Bắt buộc ghi lý do; lưu `closingEdits` (số cũ, số mới, người, lý do).
- Ca kế tiếp có `prevShiftId` trỏ tới ca này thì `prevClosing` được cập nhật theo.

## Ghi chú theo ngày trong báo cáo (28/12/2026)
- Báo cáo → Đối chiếu tiền két: nút "Ghi chú" cạnh "Xoá ca" (Quản lý). Lưu ở `daynotes/<năm-tháng-ngày>`, không gắn vào ca nên xoá ca vẫn còn; có cột riêng trong CSV đối chiếu két.

## Phụ thu ngày lễ (01/01/2027)
- Bảng `SURCHARGE` (ngày bán hàng → %): 01/01/2027 10%, 02 và 03/01/2027 5%; hết ngày tự về giá thường. Tính sau giảm giá, không tính tiền ủng hộ ca sĩ, làm tròn xuống 1.000đ.
- Hoá đơn lưu `surcharge` {pct,name,amt}; `total` đã gồm phụ thu. Bàn đã in hoá đơn mà không đổi món thì giữ mức trên tờ đã in (`t.pay.calc.sur`).
- Trong các ngày này bill in kèm hoa mai anh đào, "Chúc mừng năm mới" và lời chúc cuối bill (`festHead`, `festRule`); hết ngày tự về mẫu thường.

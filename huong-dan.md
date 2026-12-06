# Hướng dẫn web CHANAIL Nail Studio

## 1. Nội dung nên có (đã có sẵn trong bản mẫu)
1. **Trang đầu**: tên tiệm, 1 câu giới thiệu, nút "Đặt lịch" thật nổi bật.
2. **Giới thiệu**: câu chuyện tiệm, cam kết vệ sinh, sơn chính hãng, bảo hành.
3. **Bảng giá**: chia nhóm Tay, Chân, Nối & đắp, Vẽ & đính đá, Chăm sóc.
4. **Bộ sưu tập mẫu**: lọc theo phong cách, kèm giá tham khảo.
5. **Ưu đãi**: khách mới, đi nhóm, thẻ tích điểm (ghi rõ hạn dùng).
6. **Đánh giá khách**: lấy từ Google Maps hoặc Facebook.
7. **Đặt lịch**: tên, SĐT, dịch vụ, ngày, giờ, số người, ghi chú.
8. **Giờ mở cửa, địa chỉ, bản đồ, hotline/Zalo, mạng xã hội.**
9. Trên điện thoại có thanh nổi "Nhắn Zalo / Đặt lịch" ở cuối màn hình.

Nên thêm sau: ảnh không gian tiệm và đội thợ, chính sách bảo hành/hủy lịch, câu hỏi thường gặp (FAQ), thẻ quà tặng (gift card), trang giá cho mùa lễ Tết.

## 2. Cách thay nội dung (mở file `index.html` bằng Notepad hoặc VS Code)
- **Chữ** (tên tiệm, giới thiệu, địa chỉ, SĐT): bấm Ctrl+F tìm "CHANAIL", "0326 586 667", "33/27 Gò Dầu" rồi gõ đè.
- **Bảng giá**: tìm dòng `SỬA BẢNG GIÁ Ở ĐÂY`. Mỗi dòng có dạng `["Tên dịch vụ","Mô tả ngắn","Giá"]`. Giữ nguyên dấu ngoặc và dấu phẩy.
- **Mẫu nail**: tìm `SỬA MẪU NAIL Ở ĐÂY`. Mỗi dòng: `["Tên mẫu","Nhóm","màu nền","màu móng","giá"]`.
- **Giờ mở cửa**: sửa danh sách `HOURS`.
- **Link mạng xã hội, Google Maps**: tìm `facebook.com`, `instagram.com`, `zalo.me`, `maps.google.com` và dán link thật của tiệm.
- **Màu chủ đạo**: ở đầu file, dòng `--berry` (màu chính) và `--bg` (màu nền).

## 3. Thay ô màu bằng ảnh thật
Bản xem trên Claude không tải được ảnh từ web khác, nên tôi dùng ô màu minh hoạ. Khi đưa lên hosting thật:
1. Tạo thư mục `images` cạnh file `index.html`, bỏ ảnh vào (đặt tên không dấu, ví dụ `french.jpg`).
2. Nén ảnh trước (tinypng.com), cỡ khoảng 1000px chiều dài, dưới 300KB, tỉ lệ 4:5.
3. Thêm một dòng trong danh sách GALLERY (xem mục 4b), hoặc gửi ảnh cho Claude.

## 4. Đưa web lên mạng (miễn phí, chạy trên điện thoại, laptop, máy tính)
1. Tải file `chanail-web.zip`, giải nén ra thư mục `chanail-web` (gồm `index.html` và thư mục `images`).
2. Vào app.netlify.com/drop, kéo cả thư mục `chanail-web` thả vào trang.
3. Có ngay link dạng `ten-ngau-nhien.netlify.app`. Bấm "Claim" và đăng nhập (Google) để giữ web lâu dài.
4. Trong Netlify: Project configuration > Change project name, đổi thành `chanail` để có link `chanail.netlify.app` (nếu tên còn trống).
5. Bật form đặt lịch: Forms > Enable form detection, rồi kéo thả lại thư mục một lần. Vào Forms > Submission notifications > Add notification > Email để nhận lịch hẹn qua email.
6. Gắn link web vào: bio Instagram/Threads, Zalo, Google Maps (Google Business Profile).
7. Muốn tên miền riêng (chanail.vn / chanail.com, khoảng 300.000–800.000đ/năm): mua ở nhà cung cấp tên miền rồi vào Domain management trong Netlify để gắn.

## 4b. Sửa, bổ sung web sau này
- Cách dễ nhất: nhắn Claude trong dự án này điều cần sửa (gửi ảnh, giá...). Claude sửa và gửi file zip mới.
- Cập nhật lên mạng: vào trang dự án trên Netlify > Deploys, kéo thả thư mục mới vào. Link giữ nguyên.
- Tự sửa: mở `index.html` bằng Notepad hoặc VS Code, tìm các dòng `SỬA BẢNG GIÁ Ở ĐÂY`, `SỬA MẪU NAIL Ở ĐÂY`, `HOURS` và sửa chữ trong dấu ngoặc kép. Ảnh mới bỏ vào thư mục `images` (tên không dấu) rồi thêm 1 dòng vào danh sách mẫu.

## 5. Sai lầm thường gặp và cách tránh
| Sai lầm | Cách tránh |
|---|---|
| Ảnh mẫu lấy trên mạng, không phải móng thật của tiệm | Tự chụp, ánh sáng tự nhiên, nền trơn; ghi chú "mẫu tiệm làm". Ảnh mạng có thể vi phạm bản quyền và làm khách thất vọng. |
| Ảnh quá nặng, web trên điện thoại tải chậm | Nén ảnh dưới 300KB; hơn 70% khách tiệm nail xem bằng điện thoại. |
| Không có giá hoặc ghi "inbox giá" | Ghi giá "từ ..." rõ ràng; khách hay bỏ đi khi không thấy giá. |
| Nút đặt lịch khó tìm | Đặt nút ở đầu trang, cuối trang và thanh nổi trên điện thoại (đã có). |
| Số điện thoại, giờ mở cửa trên web khác với Google Maps / Facebook | Cập nhật đồng bộ một lần ở tất cả nơi. Google đánh giá thấp thông tin lệch nhau. |
| Đánh giá tự viết, tên khách giả | Chỉ dùng đánh giá thật, xin phép khách; đánh giá giả mất uy tín khi bị phát hiện. |
| Quá nhiều màu, chữ trang trí khó đọc | Giữ 2–3 màu, 1 kiểu chữ tiêu đề + 1 kiểu chữ nội dung (như bản mẫu). |
| Ưu đãi hết hạn vẫn để trên web | Ghi hạn dùng, xem lại mỗi đầu tháng. |
| Bỏ quên Google Business Profile | Tạo hồ sơ Google Maps, gắn link web vào đó. Đây là nguồn khách "nail gần đây" lớn nhất. |
| Form đặt lịch không ai nhận | Thử gửi một lần sau khi đưa lên mạng, chắc chắn tin đến điện thoại chủ tiệm. |

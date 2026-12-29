# Tố tụng – hình sự

Trang học cụm Tố tụng – hình sự (cum_id TT, 8 môn): Luật Hình sự tt-01, Tố tụng hình sự tt-02, Tội phạm học tt-03, Tố tụng dân sự tt-04, Thi hành án dân sự tt-05, Tố tụng hành chính tt-06, Luật hành chính tt-07, Khiếu nại, tố cáo tt-08. Khuôn chép từ trang Dân sự – hợp đồng (repo dan-su-hop-dong), 27/12/2026.

- Bộ não dữ liệu: Google Sheet mã HT-007 (link, ID lấy ở DANH_MUC_NAO; tab MUC, NOI_DUNG, CSPL, SUY_LUAN, HUONG_DAN).
- Cụm này nhiều mốc: BLHS, BLTTHS 2015 áp dụng đến 28/02/2027; BLHS 36/2026/QH16 và BLTTHS 50/2026/QH16 từ 01/3/2027. Căn cứ nào cũng ghi văn bản đang áp dụng và văn bản thay nó (cột tinh_trang_hieu_luc tab CSPL).

## Quy tắc
- Sửa nội dung ở Sheet, không sửa cứng trong `index.html`.
- Trang đọc Sheet qua bộ đọc chung (LT-09): `/Ky-nang-lap-luan-phap-ly/bo-doc/bo-doc.js` (xem CLAUDE.md repo Ky-nang-lap-luan-phap-ly). Trang chỉ khai `SHEET_ID`, `CUM='TT'`, `TABS`; không chép lại hàm đọc vào trang.
- Sheet phải để "Bất kỳ ai có đường liên kết – Người xem"; không đọc được thì trang hiện bản lưu nhúng trong `<script id="snap">`. Dựng lại bản lưu: xuất Sheet ra xlsx, lấy 4 tab MUC, NOI_DUNG, CSPL, SUY_LUAN thành mảng (dòng đầu là tiêu đề), nhúng vào thẻ đó, đổi khóa `ngay`.
- Liên kết sâu: `#mã nhóm`, `#mã mục`, `#ND-…`, `#CS-…`, `#SL-…`. Kiểm liên kết gãy: mở trang với `?kiem=1`.
- Cột `lien_quan` nhận mã nhóm có trên trang này, hoặc mã cụm khác có tiền tố (KN:mã, DS:mã, DNTM:mã); mã lạ bị bỏ qua và `?kiem=1` liệt kê.
- Từ 29/12/2026 bộ đọc chung đã để `CUM_NAO.TT = 'HT-007'` (anh Phát nói "sửa lên app"). Liên kết TT:mã từ trang cụm khác chỉ sáng khi url_html của HT-007 ở DANH_MUC_NAO là trang github.io của repo này (cần bật GitHub Pages: Settings > Pages > nhánh main, thư mục gốc).
- Mỗi căn cứ gắn nhãn "quy định rõ" / "quan điểm hoặc thực tiễn áp dụng" / "chưa xác minh"; cột ma_aqua hiện ở bảng căn cứ.
- Sửa CSS phải kiểm tra lại toàn trang ở cỡ hẹp (360), thường, rộng (1440, 2560 px).

## Lỗi đã gặp
- 2026-12-27: lúc dựng, máy làm việc không tải được trình duyệt tự động và không đọc trực tiếp docs.google.com; bản lưu dựng từ bản xuất xlsx của Sheet, kiểm giao diện trên trang đã đẩy lên GitHub Pages.

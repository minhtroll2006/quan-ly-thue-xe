# Quản lý thuê xe

Ứng dụng web một trang để quản lý việc cho thuê xe đạp điện: danh sách xe, khách thuê, các kỳ tiền thuê (đã thu, đang nợ, sắp tới), tiến độ hoàn vốn từng xe và lịch trả góp một chiếc xe mua theo hình thức rent-to-own.

> Dữ liệu trong repo này (`data.json`) là **dữ liệu mẫu**, tên khách và số tiền đều là bịa.

## Chạy thử

Không cần cài đặt gì. Ứng dụng chỉ gồm `index.html` và `data.json`.

- **GitHub Pages:** vào *Settings → Pages*, chọn nhánh `main`, thư mục `/ (root)`. Trang sẽ có ở `https://<tên-tài-khoản>.github.io/<tên-repo>/`.
- **Trên máy:** chạy `python3 -m http.server` trong thư mục này rồi mở `http://localhost:8000`.

## Dữ liệu được lưu ở đâu

- Lần mở đầu tiên, ứng dụng đọc `data.json` rồi lưu vào trình duyệt (localStorage). Từ đó mọi thay đổi chỉ nằm trong trình duyệt đó.
- Nút **Xuất dữ liệu** tải về một file JSON để sao lưu hoặc chuyển sang máy khác; nút **Nhập dữ liệu** nạp lại file đó.
- Khi mở như một Artifact trên Claude, ứng dụng dùng kho dữ liệu của tài khoản Claude thay cho trình duyệt.

## Cấu trúc `data.json`

| Mục | Nội dung |
|---|---|
| `bikes` | Xe: tên, loại, ngày mua, giá mua, giá thuê/tuần, trạng thái |
| `customers` | Khách: tên, xe đang thuê, giá thuê, tính theo tuần hay ngày, đang thuê hay không |
| `charges` | Từng kỳ tiền thuê: khách, xe, ngày đến hạn, số tiền, đã thu chưa |
| `orca` | Lịch trả góp: kỳ (`n`, 0 là tiền cọc), ngày, số tiền, đã trả chưa |
| `meta` | Tiêu đề và mô tả của tab Trả góp |

# Kho chức năng TechCourse Hub — đặt trên GitHub (CHỈ ANH ĐỌC)

Kho gồm 2 thứ, nằm trong 1 repo GitHub **công khai**, dùng miễn phí:
- `kho.json`: danh mục gói (tên, ngành, giá, phiên bản, nhật ký). Hub của khách đọc file này.
- `goi/*.tcp`: file gói đã ký. Ai tải về cũng không sửa được (sai chữ ký thì Hub từ chối).
  Gói tính phí vẫn cần mã bản quyền mới chạy quá thời gian dùng thử, nên để repo công khai là an toàn.

## Tạo kho (1 lần)
1. Tạo tài khoản github.com và cài **GitHub Desktop**.
2. Trên GitHub: **New repository**, đặt tên `techcourse-kho`, chọn **Public**, tick **Add a README**.
3. Trong GitHub Desktop: **Clone** repo về máy, ví dụ `D:\techcourse-kho`.
4. Chép file `kho.json` trong thư mục này vào `D:\techcourse-kho`, rồi trong GitHub Desktop bấm **Commit** và **Push**.
5. Mở `kho.json` trên GitHub, bấm **Raw**, chép địa chỉ dạng
   `https://raw.githubusercontent.com/TEN_ANH/techcourse-kho/main/kho.json`
   rồi dán vào Google Sheet quầy, trang `CaiDat`, dòng `kho_url`.

## Phát hành gói mới hoặc bản cập nhật
1. Viết hoặc nhờ AI viết file mẫu `.json` có khối `"kho"` (xem CHUAN_MAU.md mục 9), rồi thử trên máy anh.
2. Tăng `version`:
   - Sửa lỗi nhỏ: `1.1.0` → `1.1.1`. Đây là **bản vá**, Hub khách tự cài.
   - Thêm cột, màn hình, báo cáo: `1.1.1` → `1.2.0`. Đây là **bản tính năng**, khách bấm "Cập nhật".
3. Kéo file `.json` thả vào `cong_cu_cua_anh\PHAT_HANH_GOI.bat`.
   Máy tự ký, chép vào kho, sửa `kho.json`, rồi push lên GitHub.
   Nếu máy báo lỗi git thì mở GitHub Desktop, bấm **Push**.
4. Khách thấy bản mới trong vòng 30 phút.

Mỗi bản phát hành là 1 commit trên GitHub, nên có đủ lịch sử. Bản lỗi thì bấm **Revert** commit đó, hoặc phát hành bản vá mới.

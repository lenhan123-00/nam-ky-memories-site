# Hướng dẫn đưa Nam Kỳ Memories lên web

## Thư mục này gồm
- `index.html` — trang web (một file duy nhất).
- `anh/` — nơi bỏ ảnh thật. Tên file lấy từ `anh/DANH_SACH_ANH.txt` (ví dụ `gd-market.jpg`).

## Bước 1. Thêm ảnh thật
1. Chạy `tai_anh_nam_ky_8_chu_de.py` trong bộ tư liệu của bạn (cần Python và internet), hoặc vào các link trong `Danh_Muc_Kho_Anh_Nam_Ky_8_Chu_De.csv` để tự chọn ảnh.
2. Chọn ảnh đúng với từng địa danh, đổi tên theo `anh/DANH_SACH_ANH.txt`, bỏ vào thư mục `anh/`.
3. Ghi nguồn ảnh: mở `index.html` bằng Notepad, tìm `ANH_NGUON`, thêm dòng như
   `'gd-market':'Saigoneer, chợ Bến Thành thập niên 1920'`.
4. Điền trích báo: tìm `const ENR`, trong từng địa danh thêm
   `press:{q:"nguyên văn đoạn báo", s:"Gia Định báo, số …, ngày …"}`.
5. Chỉnh vị trí số trên ảnh: mở trang, giữ **Shift** và bấm vào vật cần đánh dấu để đọc `x, y`, rồi sửa trong `ENR`.

Địa danh nào chưa có ảnh trong `anh/` thì trang vẫn dùng ảnh mặc định.

## Bước 2. Thử trên máy
Bấm đúp `index.html`. Muốn thử đúng như trên mạng, mở CMD trong thư mục và chạy `python -m http.server 8000`, rồi vào http://localhost:8000.

## Bước 3. Đưa lên web (chọn một cách, đều miễn phí)

### Cách A: Netlify Drop (nhanh nhất, không cần tài khoản GitHub)
1. Vào https://app.netlify.com/drop
2. Kéo cả thư mục `nam-ky-memories-site` (đã giải nén) vào khung.
3. Vài giây sau bạn có link dạng `https://ten-ngau-nhien.netlify.app`. Đăng ký tài khoản để giữ link lâu dài và đổi tên miền con.
4. Sửa nội dung về sau: kéo thả lại thư mục mới vào mục Deploys của site.

### Cách B: GitHub Pages
1. Tạo tài khoản và một repository mới trên github.com, chế độ Public.
2. Bấm **Add file → Upload files**, kéo `index.html` và thư mục `anh` vào, rồi **Commit**.
3. Vào **Settings → Pages**, mục Branch chọn `main` và thư mục `/ (root)`, bấm Save.
4. Sau 1–2 phút trang có tại `https://TEN-CUA-BAN.github.io/TEN-REPO/`.

### Cách C: Cloudflare Pages
1. Vào dash.cloudflare.com, chọn **Workers & Pages → Create → Pages → Upload assets**.
2. Đặt tên dự án, kéo thư mục vào, bấm Deploy.

## Lưu ý trước khi công khai
- **Bản quyền ảnh:** ảnh trên Wikimedia Commons có giấy phép riêng, thường yêu cầu ghi tác giả và giấy phép. Ảnh trên Saigoneer và các trang khác thường không được tự do dùng lại, nên xin phép hoặc chỉ dẫn link. Ảnh báo từ Gallica hoặc Thư viện Quốc gia cần ghi nguồn.
- **Ảnh mặc định:** các ảnh hiện có trong trang là ảnh dựng lại bằng AI, lưu trên máy chủ Google (`lh3.googleusercontent.com`). Link kiểu này có thể hết hạn. Muốn chắc chắn, hãy tải chúng về, bỏ vào `anh/` với đúng tên file.
- **Internet:** trang cần mạng để tải Tailwind và font từ CDN. Nếu muốn chạy offline thì phải tải các thư viện này về.
- **Cập nhật:** mỗi lần sửa `index.html` hoặc thêm ảnh, đăng lại theo cách đã dùng.

## Dùng trên cả điện thoại và máy tính
- Trang là **một bản duy nhất**, tự co giãn theo màn hình (bản đồ và danh sách xếp chồng trên điện thoại, đặt cạnh nhau trên máy tính). Chỉ cần đăng một lần, ai mở link cũng dùng được.
- Trang đã có thêm `manifest.webmanifest`, `sw.js` và biểu tượng, nên có thể **cài như app**: Android/Chrome bấm "Cài đặt ứng dụng" hoặc "Thêm vào màn hình chính"; iPhone mở bằng Safari, bấm Chia sẻ rồi "Thêm vào MH chính". Chức năng này chỉ chạy khi trang ở địa chỉ `https://` (Netlify, GitHub Pages, Cloudflare đều có sẵn). Hãy nhớ đăng cả các file mới (`sw.js`, `manifest.webmanifest`, `icon-*.png`) cùng `index.html`.

## Lưu dữ liệu của người dùng
1. **Lưu trên máy người dùng (đang dùng, không cần máy chủ).** Sổ tay "đã xem / yêu thích" và ngôn ngữ được lưu bằng `localStorage`. Mỗi người có dữ liệu riêng trên từng trình duyệt, miễn phí, nhưng **không đồng bộ** giữa điện thoại và máy tính, và mất nếu xóa dữ liệu trình duyệt.
2. **Lưu trên máy chủ (khi cần đồng bộ hoặc thu thập đóng góp).** Dùng dịch vụ như Firebase hoặc Supabase: người dùng đăng nhập, dữ liệu lưu theo tài khoản nên điện thoại và máy tính thấy giống nhau. Cần viết thêm code đăng nhập và đọc/ghi dữ liệu, và có chi phí hoặc giới hạn gói miễn phí.
3. **Dữ liệu của bạn (địa danh, ảnh, trích báo)** nằm sẵn trong `index.html` và `anh/`. Muốn người khác góp thêm tư liệu mà không sửa code, cần dùng cách số 2 kèm bước duyệt bài.

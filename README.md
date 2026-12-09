# Cỏ May Handmade

Website bán đồ handmade (nến thơm, trang sức, quà tặng và phụ kiện) xây dựng bằng Next.js và MariaDB. Đây là đề tài thực tập tốt nghiệp ngành Công nghệ thông tin, thực hiện tại Công ty TNHH Nguyên Luân.

## Công nghệ sử dụng

- TypeScript, Next.js 16 (App Router, Turbopack)
- Tailwind CSS v4, thư viện `motion` cho hiệu ứng
- MariaDB 11.8, Prisma 7 (cấu hình trong `prisma7.config.ts`)
- Xác thực: `jsonwebtoken` + cookie httpOnly `session`, mật khẩu băm bằng `bcryptjs`
- Kiểm tra dữ liệu: `zod` (một schema dùng chung cho frontend và API)
- Gửi email: `nodemailer` (Gmail)
- Trợ lý AI tư vấn sản phẩm: Google Gemini

## Chức năng

**Khách hàng**

- Xem danh sách sản phẩm, tìm theo tên, lọc theo danh mục và khoảng giá, sắp xếp
- Trang chi tiết sản phẩm, đánh giá và điểm sao trung bình, gợi ý mua kèm, sản phẩm đã xem gần đây
- Đăng ký, đăng nhập (nhập sai mật khẩu nhiều lần sẽ bị khóa tạm 15 phút)
- Trang tài khoản và sổ địa chỉ
- Danh sách yêu thích (`/wishlist`)
- Giỏ hàng (lưu ở trình duyệt, giới hạn theo tồn kho)
- Đặt hàng, thanh toán COD hoặc chuyển khoản (có mã QR VietQR, đơn chuyển khoản quá 15 phút chưa thanh toán sẽ tự hủy và hoàn kho)
- Mã giảm giá (voucher) và phí vận chuyển, xem danh sách voucher ngay ở trang thanh toán
- Xem lịch sử đơn, tự hủy đơn hoặc đổi thông tin nhận hàng khi đơn chưa được xử lý
- Gửi yêu cầu đặt làm sản phẩm theo ý muốn
- Viết đánh giá (chỉ khi đã có đơn hoàn tất chứa đúng sản phẩm đó)
- Trợ lý AI tư vấn sản phẩm và nút liên hệ nổi (Messenger, Zalo)

**Quản trị (Admin)**

- Trang tổng quan: doanh thu, biểu đồ theo ngày, sản phẩm bán chạy, sản phẩm sắp hết hàng
- Quản lý đơn hàng: đổi trạng thái theo luật chuyển trạng thái, hủy đơn (hoàn kho), xác nhận đã nhận tiền chuyển khoản
- Quản lý sản phẩm: thêm, sửa, ẩn/hiện sản phẩm, tải ảnh sản phẩm lên
- Sổ kho: theo dõi nhập, xuất và tồn của từng sản phẩm
- Quản lý mã giảm giá (voucher)
- Quản lý khách hàng
- Báo giá cho các yêu cầu đặt làm theo yêu cầu, duyệt đánh giá
- Nhật ký thao tác của Admin

**Phân quyền:** Guest, Customer, Admin. Tài khoản Admin chỉ tạo bằng seed, không có trang đăng ký Admin.

## Cài đặt và chạy

Yêu cầu: Node.js 20 trở lên (kèm npm) và MariaDB 11.8 đang chạy trên máy.

**Lưu ý:** mọi lệnh bên dưới phải chạy trong thư mục dự án `shop-handmade` (thư mục có file `package.json`). Chạy `npx prisma` ở thư mục khác sẽ tải nhầm phiên bản Prisma và báo lỗi.

1. Tải mã nguồn và cài thư viện:

   ```bash
   git clone https://github.com/Duydeptrai-05/shop-handmade.git
   cd shop-handmade
   npm install        # cài toàn bộ thư viện trong package.json
   ```

2. Tạo file `.env` từ file mẫu rồi điền giá trị của bạn:

   ```bash
   cp .env.example .env
   ```

   Trên PowerShell dùng `Copy-Item .env.example .env`.

   Mở `.env` và điền tối thiểu 3 nhóm biến sau (xem ghi chú trong chính file `.env.example`):
   - `DATABASE_URL`: chuỗi kết nối MariaDB. Chỉ sửa tên đăng nhập và mật khẩu, giữ nguyên phần còn lại. Ví dụ: `mysql://root:matkhau@localhost:3306/shop_handmade_db`
   - `JWT_SECRET`: một chuỗi ngẫu nhiên dài từ 32 ký tự trở lên, dùng để ký đăng nhập.
   - `NEXT_PUBLIC_BANK_*`: thông tin tài khoản nhận tiền, dùng để tạo mã QR chuyển khoản.

   Các biến còn lại là tùy chọn (xem mục "Biến môi trường" bên dưới).

3. Tạo database trong MariaDB (tên trùng với `DATABASE_URL` trong `.env`), ví dụ:

   ```sql
   CREATE DATABASE shop_handmade_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
   ```

   Dùng `utf8mb4` để lưu được tiếng Việt có dấu.

4. Tạo Prisma Client và bảng dữ liệu. Với Prisma 7 của project này, mọi lệnh Prisma đều phải kèm `--config prisma7.config.ts`:

   ```bash
   # Tạo Prisma Client (sinh ra thư mục generated/)
   npx prisma generate --config prisma7.config.ts

   # Tạo các bảng trong database theo thư mục prisma/migrations
   npx prisma migrate deploy --config prisma7.config.ts
   ```

5. Nạp dữ liệu mẫu:

   ```bash
   npx tsx prisma/seed.ts
   ```

   Lệnh này tạo 3 danh mục, 15 sản phẩm, 1 tài khoản Admin, 4 tài khoản khách mẫu, 5 đơn hàng mẫu và 2 đánh giá mẫu. Chạy lại nhiều lần vẫn an toàn, không tạo dữ liệu trùng.

6. Chạy web:

   ```bash
   npm run dev
   ```

   Mở http://localhost:3000. Trang quản trị ở http://localhost:3000/admin/login.

**Lỗi thường gặp**

- Seed báo "Thiếu DATABASE_URL": chưa tạo file `.env` hoặc chưa điền `DATABASE_URL`.
- Không kết nối được database: kiểm tra MariaDB đang chạy, rồi xem lại `DATABASE_URL`. Hai lỗi hay gặp là còn nguyên chữ `USER` và `PASSWORD` của file mẫu chưa đổi, hoặc bị lặp `mysql://` hai lần.
- Báo lỗi `prisma generate is a Prisma 7 command and is not available in Prisma 8`: đang đứng sai thư mục. Chạy `cd shop-handmade` rồi chạy lại.
- Seed báo không tìm thấy `generated/prisma/client`: chưa chạy `npx prisma generate --config prisma7.config.ts` ở bước 4.

## Biến môi trường

| Biến                                         | Bắt buộc | Ý nghĩa                                                                                          |
| -------------------------------------------- | -------- | ------------------------------------------------------------------------------------------------ |
| `DATABASE_URL`                               | Có       | Chuỗi kết nối MariaDB                                                                            |
| `JWT_SECRET`                                 | Có       | Chuỗi bí mật để ký đăng nhập                                                                     |
| `NEXT_PUBLIC_BANK_ID`                        | Có       | Mã ngân hàng dùng tạo mã QR (ví dụ `mb`)                                                         |
| `NEXT_PUBLIC_BANK_NAME`                      | Có       | Tên ngân hàng hiển thị cho khách                                                                 |
| `NEXT_PUBLIC_BANK_ACCOUNT`                   | Có       | Số tài khoản nhận tiền                                                                           |
| `NEXT_PUBLIC_BANK_HOLDER`                    | Có       | Tên chủ tài khoản                                                                                |
| `SEED_ADMIN_USERNAME`, `SEED_ADMIN_PASSWORD` | Không    | Tài khoản Admin khi chạy seed (mặc định `admin` / `Admin@123`)                                   |
| `SEED_CUSTOMER_PASSWORD`                     | Không    | Mật khẩu chung của khách mẫu (mặc định `Customer@123`)                                           |
| `GEMINI_API_KEY`, `GEMINI_MODEL`             | Không    | Trợ lý AI. Không điền thì chức năng này không hoạt động                                          |
| `GMAIL_USER`, `GMAIL_APP_PASSWORD`           | Không    | Gửi email qua Gmail (dùng mật khẩu ứng dụng). Không điền thì chức năng gửi email không hoạt động |
| `APP_URL`                                    | Không    | Địa chỉ website                                                                                  |

## Tài khoản mẫu

| Vai trò  | Đăng nhập                                                        | Mật khẩu       |
| -------- | ---------------------------------------------------------------- | -------------- |
| Admin    | `admin` (tại `/admin/login`)                                     | `Admin@123`    |
| Customer | `mai@example.com` (và các khách mẫu khác trong `prisma/seed.ts`) | `Customer@123` |

Tài khoản Admin lấy từ `SEED_ADMIN_USERNAME` và `SEED_ADMIN_PASSWORD` trong `.env`. Admin và Customer dùng chung cookie `session`, nên khi thử cả hai vai trò hãy dùng thêm cửa sổ ẩn danh.

## Cấu trúc thư mục

```
prisma/             schema.prisma, migrations và seed.ts
lib/                mã dùng chung (auth, validation, prisma, hàm hủy đơn quá hạn...)
src/app/            các trang và API route (App Router)
src/components/     component giao diện
src/proxy.ts        chặn truy cập theo vai trò (Next 16 thay cho middleware)
public/             ảnh sản phẩm và tài nguyên tĩnh
docs/               tài liệu API (Postman collection)
```

Thư mục `lib/` nằm ở gốc project, ngang hàng `src/`. Project không dùng alias `@/`, mọi import dùng đường dẫn tương đối.

## Tài liệu API và kiểm thử

File Postman collection nằm ở `docs/shop-handmade_postman_collection.json` (104 request, chia thành 16 thư mục).

Cách dùng: mở Postman, chọn Import, chọn file này. Để chạy cả bộ kiểm thử, dùng Collection Runner và chạy theo thứ tự thư mục từ 1 đến 16.

Hai request tải ảnh (Tải ảnh tham khảo, Tải ảnh sản phẩm) cần chép một ảnh vào thư mục làm việc của Postman (Settings, General, Working directory), rồi chọn lại ảnh ở trường `file` trước khi chạy.

Lưu ý: bộ kiểm thử làm thay đổi tồn kho và đơn hàng trong database, nên chạy trên database mới vừa seed.

Định dạng phản hồi thống nhất: thành công `{ "success": true, "data": ... }`, thất bại `{ "success": false, "message": "..." }`.

## Ghi chú thiết kế

- Giá tính lại từ database ở server, client chỉ gửi `productId` và `quantity`.
- `customerId` của đơn lấy từ token đăng nhập, không lấy từ dữ liệu client gửi lên.
- Trừ kho và hoàn kho nằm trong `prisma.$transaction`.
- Sản phẩm không bị xóa cứng mà chỉ ẩn (`isActive`), để không mất dữ liệu của các đơn cũ.
- Chuyển khoản là đối soát thủ công: khách chuyển theo nội dung `COMAY <mã đơn>`, Admin kiểm tra tiền về rồi bấm xác nhận. Cổng thanh toán tự động (VNPay, MoMo) chưa làm.

# 🚀 Hướng Dẫn Vibe Coding với Antigravity — Từ 0 đến Website trên Vercel

> **Đối tượng:** Người không biết code, muốn tạo website bằng AI và deploy lên internet.
> **Công cụ:** VS Code + Antigravity (AI Coding Agent) + Vercel (hosting miễn phí)

---

## 📋 Tổng Quan Quy Trình

```mermaid
flowchart LR
    A["1. Chuẩn bị"] --> B["2. Khởi tạo Project"]
    B --> C["3. Vibe Code với AI"]
    C --> D["4. Xem trước & Chỉnh sửa"]
    D --> E["5. Deploy lên Vercel"]
    E --> F["🌐 Website Online!"]
```

---

## Bước 1: Chuẩn Bị Môi Trường

### 1.1 Cài đặt phần mềm cần thiết

| Phần mềm | Mục đích | Link tải |
|-----------|----------|----------|
| **VS Code** | Editor để viết code | [code.visualstudio.com](https://code.visualstudio.com/) |
| **Node.js** (LTS) | Chạy website trên máy | [nodejs.org](https://nodejs.org/) |
| **Git** | Quản lý code | [git-scm.com](https://git-scm.com/) |
| **Antigravity Extension** | AI coding agent | Cài từ VS Code Marketplace |

### 1.2 Tạo tài khoản

- **GitHub** — [github.com](https://github.com/) (để lưu code lên cloud)
- **Vercel** — [vercel.com](https://vercel.com/) (để deploy website, đăng nhập bằng GitHub)

> [!TIP]
> Cài Node.js xong, mở Terminal (trong VS Code: `Ctrl + ~`) gõ `node -v` để kiểm tra. Nếu hiện số phiên bản là OK.

---

## Bước 2: Khởi Tạo Project

### 2.1 Tạo thư mục project

1. Mở VS Code
2. Mở Terminal (`Ctrl + ~`)
3. Nhắn cho Antigravity:

> **Prompt mẫu:**
> ```
> Tạo cho tôi một project Next.js mới trong thư mục hiện tại.
> Sử dụng TypeScript và Tailwind CSS.
> ```

AI sẽ tự chạy lệnh tạo project cho bạn. Bạn chỉ cần **bấm Approve** khi được hỏi.

### 2.2 Cấu trúc project cơ bản (để biết, không cần nhớ)

```
my-website/
├── src/
│   ├── app/          ← Trang chính của website
│   └── components/   ← Các phần giao diện (header, footer, v.v.)
├── public/           ← Hình ảnh, icon
├── package.json      ← Thông tin project
└── ...
```

> [!NOTE]
> Bạn không cần hiểu hết cấu trúc này. AI sẽ tự biết file nào cần sửa.

---

## Bước 3: Vibe Coding — Nói Cho AI Làm

Đây là phần **quan trọng nhất**. Bạn mô tả website bằng **tiếng Việt tự nhiên**, AI sẽ code cho bạn.

### 3.1 Mô tả tổng thể website

> **Prompt mẫu:**
> ```
> Tạo cho tôi một website giới thiệu thương hiệu trà kombucha.
> Website cần có:
> - Navbar với logo và menu điều hướng
> - Hero section với hình ảnh lớn và slogan
> - Phần giới thiệu về sản phẩm
> - Phần testimonial đánh giá từ khách hàng
> - Footer với thông tin liên hệ
>
> Tone màu: xanh lá tự nhiên, trắng, nâu đất.
> Phong cách: hiện đại, organic, premium.
> ```

### 3.2 Cung cấp nội dung cụ thể

> **Prompt mẫu:**
> ```
> Cập nhật phần Footer với thông tin liên hệ:
> - Tên: Nguyễn Văn A
> - SĐT: 0912 345 678
> - Email: contact@mybrand.vn
> - Địa chỉ: 123 Đường ABC, Quận 1, TP.HCM
> ```

### 3.3 Thêm hình ảnh

1. Bỏ hình vào thư mục `public/images/`
2. Nhắn AI:

> ```
> Sử dụng hình public/images/logo.png làm logo cho website.
> Sử dụng hình public/images/hero.jpg làm ảnh nền cho hero section.
> ```

### 3.4 Chỉnh sửa giao diện

Bạn có thể yêu cầu bất cứ điều gì:

> ```
> Làm cho website responsive trên điện thoại.
> Font chữ phần tiêu đề to hơn.
> Thêm hiệu ứng hover cho các nút.
> Đổi màu nền navbar thành trong suốt.
> Chữ phần bên phải nhỏ lại.
> Nút X trên mobile bị lệch, sửa lại cho thẳng.
> ```

> [!IMPORTANT]
> **Mẹo Vibe Coding hiệu quả:**
> - Mô tả **cụ thể** những gì bạn muốn thay đổi
> - Nếu không ưng, nói lại: *"Không được, thử cách khác"* hoặc *"Quay lại bản trước"*
> - Mỗi lần chỉ nên yêu cầu **1-2 thay đổi** để dễ kiểm tra
> - Có thể gửi **hình screenshot** kèm mô tả lỗi để AI hiểu chính xác hơn

---

## Bước 4: Xem Trước Website Trên Máy

### 4.1 Chạy website ở chế độ phát triển

Nhắn AI:

> ```
> Chạy website lên cho tôi xem thử.
> ```

Hoặc tự gõ trong Terminal:

```bash
npm run dev
```

Website sẽ chạy tại `http://localhost:3000` — mở trình duyệt để xem.

### 4.2 Kiểm tra responsive

- Thu nhỏ cửa sổ trình duyệt để xem giao diện mobile
- Hoặc bấm `F12` → chọn icon điện thoại ở góc trên để mô phỏng màn hình nhỏ

### 4.3 Lặp lại Bước 3

Xem thử → Không ưng → Nhắn AI chỉnh → Xem lại → Ưng thì qua bước tiếp.

---

## Bước 5: Đẩy Code Lên GitHub

### 5.1 Tạo repository trên GitHub

1. Vào [github.com/new](https://github.com/new)
2. Đặt tên repo (ví dụ: `my-website`)
3. Chọn **Private** hoặc **Public**
4. Bấm **Create repository**

### 5.2 Đẩy code lên

Nhắn AI:

> ```
> Đẩy code lên GitHub repo: https://github.com/username/my-website.git
> ```

AI sẽ chạy các lệnh Git cho bạn. Bạn chỉ cần **Approve**.

> [!NOTE]
> Lần đầu có thể cần đăng nhập GitHub trong Terminal. Làm theo hướng dẫn trên màn hình.

---

## Bước 6: Deploy Lên Vercel

### 6.1 Kết nối Vercel với GitHub

1. Vào [vercel.com](https://vercel.com/) → **Log in** bằng tài khoản GitHub
2. Bấm **"Add New..."** → **"Project"**
3. Chọn repo GitHub vừa tạo (`my-website`)
4. Vercel tự nhận diện là project Next.js → **Bấm "Deploy"**

### 6.2 Chờ deploy

- Vercel sẽ tự build và deploy trong **1-3 phút**
- Khi hoàn tất, bạn nhận được link dạng: `https://my-website.vercel.app`

### 6.3 Mua domain (tùy chọn)

Nếu muốn tên miền riêng (ví dụ: `www.mybrand.vn`):
1. Mua domain từ nhà cung cấp (Tenten, Namecheap, GoDaddy...)
2. Trong Vercel → **Settings** → **Domains** → Thêm domain
3. Trỏ DNS theo hướng dẫn của Vercel

---

## Bước 7: Cập Nhật Website Sau Này

Mỗi khi muốn thay đổi website:

1. **Mở project** trong VS Code
2. **Nhắn AI** yêu cầu chỉnh sửa
3. **Xem thử** bằng `npm run dev`
4. **Đẩy code lên GitHub**:
   > ```
   > Commit và push thay đổi lên GitHub với message "cập nhật giao diện"
   > ```
5. **Vercel tự động deploy** — không cần làm gì thêm! 🎉

---

## 💡 Tổng Hợp Các Prompt Hay Dùng

| Tình huống | Prompt mẫu |
|------------|------------|
| Bắt đầu project | *"Tạo website Next.js với Tailwind CSS giới thiệu [sản phẩm/dịch vụ]"* |
| Thêm trang mới | *"Tạo thêm trang Liên Hệ với form nhập tên, email, tin nhắn"* |
| Đổi màu sắc | *"Đổi tone màu website sang xanh navy và vàng gold"* |
| Thêm animation | *"Thêm hiệu ứng fade-in khi scroll đến mỗi section"* |
| Sửa lỗi giao diện | *"Phần menu trên điện thoại bị lệch, sửa lại cho cân"* |
| Đa ngôn ngữ | *"Thêm chức năng chuyển đổi ngôn ngữ Việt - Anh"* |
| Tối ưu SEO | *"Thêm meta tags SEO cho tất cả các trang"* |
| Chạy thử | *"Chạy website lên cho tôi xem"* |
| Deploy | *"Commit và push code lên GitHub"* |

---

## ⚠️ Lưu Ý Quan Trọng

> [!CAUTION]
> - **Không xóa** thư mục `node_modules` hay file `package-lock.json` trừ khi AI hướng dẫn
> - **Không sửa code tay** nếu bạn không biết code — hãy để AI làm
> - **Luôn commit** trước khi yêu cầu thay đổi lớn để có thể quay lại nếu cần

> [!TIP]
> **Vercel miễn phí** cho các project cá nhân với giới hạn rộng rãi. Bạn không cần trả tiền trừ khi website có lượng truy cập rất lớn.

---

## 🔄 Tóm Tắt Toàn Bộ Quy Trình

```
Cài VS Code + Node.js + Git
        ↓
Cài Extension Antigravity
        ↓
Nhắn AI tạo project Next.js
        ↓
Nhắn AI thiết kế từng phần giao diện
        ↓
Chạy npm run dev → Xem thử → Chỉnh sửa
        ↓
Tạo repo GitHub → Push code
        ↓
Vercel import repo → Deploy
        ↓
🌐 Website online!
        ↓
Muốn sửa? → Nhắn AI → Push → Tự deploy!
```

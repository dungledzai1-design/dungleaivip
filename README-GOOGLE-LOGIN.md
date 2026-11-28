# 🔑 Bật Đăng nhập Google cho Dlee AI (5 phút)

Code Google OAuth **đã hoàn thiện đầy đủ** trên server (`/auth/google` → Google → callback → tự tạo tài khoản + đăng nhập). Để bật, chỉ cần 2 biến môi trường sau trên Render:

## Bước 1 — Tạo Client ID & Secret trên Google Cloud (miễn phí)

1. Mở https://console.cloud.google.com/ → đăng nhập bằng Gmail của bạn.
2. Góc trên: **Select project → New Project** → tên `Dlee AI` → Create → **chọn project này**.
3. Menu ☰ → **APIs & Services → OAuth consent screen**:
   - User Type: **External** → Create
   - App name: `Dlee AI` · User support email: email của bạn
   - Developer contact: email của bạn → **Save** (các bước sau để trống được)
4. **APIs & Services → Credentials → Create Credentials → OAuth client ID**:
   - Application type: **Web application**
   - **Authorized redirect URIs** — thêm chính xác:
     ```
     https://dungleai-d00b.onrender.com/auth/google/callback
     ```
   - Create → copy **Client ID** và **Client Secret**.

## Bước 2 — Thêm vào Render

1. Dashboard Render → service **dungleaivip** (hoặc tên service của Dlee AI).
2. Tab **Environment** → **Add Environment Variable**, thêm 2 dòng:
   - `GOOGLE_CLIENT_ID` = Client ID vừa copy (dạng `xxxx.apps.googleusercontent.com`)
   - `GOOGLE_CLIENT_SECRET` = Client Secret (dạng `GOCSPX-...`)
3. **Save** → Render tự deploy lại (~2 phút).

## Bước 3 — Thử

Mở https://dungleai-d00b.onrender.com → **"Tiếp tục với Google"** → chọn tài khoản Gmail → vào thẳng chat. Tài khoản Google tạo 1 lần duy nhất theo email, miễn phí 3 lượt/ngày như tài khoản thường.

> 💡 Gửi 2 giá trị này cho trợ lý (agent) là có thể được thêm vào env + deploy giúp ngay, không cần tự làm gì thêm.

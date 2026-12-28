---
title: NAFNet
emoji: 🔥
colorFrom: purple
colorTo: green
sdk: docker
app_port: 7860
pinned: false
---

# NAFNet FastAPI Backend

Backend này kết nối trực tiếp với repo NAFNet đã clone sẵn trong:

```text
backend/NAFNet/NAFNet-main
```

Không cần clone lại và không cần di chuyển folder.

## Cấu trúc quan trọng

```text
backend/
├── app/
├── NAFNet/
│   └── NAFNet-main/
│       ├── basicsr/
│       ├── options/
│       └── setup.py
├── weights/
├── uploads/
├── outputs/
├── requirements.txt
└── run.py
```

## Cài thư viện

Dùng Python 3.13 (các phiên bản trong `requirements.txt` đã được chạy thử với bản này).

Chạy tại thư mục `backend`, không chạy trong `backend/NAFNet`:

```powershell
cd c:\Users\Admin\Documents\Nam3_Ky2\CV\Final\backend
pip install -r requirements.txt
```

Bạn đã cài requirements của NAFNet trong `NAFNet/NAFNet-main` rồi thì vẫn nên chạy lệnh trên để cài thêm FastAPI.

## Checkpoint

Đặt checkpoint vào:

```text
backend/weights/nafnet_sidd_width32.pth
backend/weights/nafnet_sidd_width64.pth
backend/weights/nafnet_custom.pth
```

Nếu thiếu checkpoint, backend trả lỗi 503 kèm tên file còn thiếu, không tạo ảnh giả.

## Chạy API

Chạy tại thư mục `backend`:

```powershell
python run.py
```

Mở Swagger:

```text
http://127.0.0.1:8000/docs
```

## API endpoints

```text
GET  /api/health
GET  /api/models
POST /api/restore
POST /api/restore-json
GET  /api/outputs/{filename}
```

## Test curl

Trả file ảnh trực tiếp:

```bash
curl -X POST "http://127.0.0.1:8000/api/restore" \
  -F "file=@test.jpg" \
  --output output.png
```

Trả JSON:

```bash
curl -X POST "http://127.0.0.1:8000/api/restore-json" \
  -F "file=@test.jpg" \
  -F "task=denoise"
```

## Flutter base URL

Flutter Web Chrome:

```text
http://127.0.0.1:8000
```

Android Emulator:

```text
http://10.0.2.2:8000
```

Điện thoại thật cùng WiFi:

```text
http://IP_LAN_CUA_MAY_TINH:8000
```

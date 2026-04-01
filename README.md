# E-Commerce Fraud Detection System

Dự án demo tích hợp Machine Learning để phát hiện giao dịch gian lận trong thời gian thực trên nền tảng thương mại điện tử.

---

## Kiến trúc hệ thống
Hệ thống được thiết kế theo kiến trúc Microservices tách biệt giữa nghiệp vụ và dịch vụ AI:

* **Frontend (FE):** Xây dựng bằng **Next.js**. Giao diện mua sắm và thanh toán mượt mà.
* **Backend (BE):** Xây dựng bằng **Express.js (Node.js)**. Xử lý logic đơn hàng và đóng vai trò trung gian kết nối với AI.
* **AI Service:** Xây dựng bằng **FastAPI (Python)**. Dịch vụ chuyên biệt để dự đoán gian lận.
* **Data Analysis:** Sử dụng **Jupyter Notebook** để phân tích tập dữ liệu gốc.

---

## Công nghệ sử dụng

### Giao diện & Máy chủ
- **Next.js 16+**: Rendering phía server và tối ưu hóa hiệu năng.
- **Express.js**: Framework mạnh mẽ cho Node.js để xây dựng RESTful API.
- **FastAPI**: Tốc độ cao, hỗ trợ kiểm tra kiểu dữ liệu tự động cho Python.

### Machine Learning
- **Logistic Regression**: Mô hình phân loại nhị phân hiệu quả để xác định giao dịch Gian lận (1) hoặc Hợp lệ (0).
- **Scikit-learn**: Thư viện chính để huấn luyện và triển khai model.
- **Pandas & Seaborn**: Xử lý và trực quan hóa dữ liệu trong file phân tích.

---

## Cấu trúc dự án
```text
├── FE/                   # Next.js App
├── BE/                   # Node.js Express API
└── ai_service/           # Python FastAPI Service
    ├── main.py           # API Endpoint 
    ├── fraud.ipynb       # File phân tích dữ liệu trực quan (EDA)  
    └── logreg.pkl        # File model Logistic Regression đã train

```
## Cách chạy dự án

### ai_service
```
- cd ai_service

- Tạo môi trường ảo (Khuyến khích):
python -m venv venv
- Kích hoạt:
Windows: .\venv\Scripts\activate
acOS/Linux: source venv/bin/activate

- Cài đặt thư viện:
pip install -r requirements.txt

- Chạy service
uvicorn main:app --reload --port 8000
```

### FE, BE

```
- cd FE hoặc BE

- Tải các package:
npm i 

- Trong BE có env.example có các biến sẵn:
Tạo file .env

- Chạy dự án
npm run dev
```
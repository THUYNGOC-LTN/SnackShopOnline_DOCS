

# ARCHITECTURE.md (FULL)
# System Architecture

## 1. Tổng quan hệ thống

Hệ thống được xây dựng theo mô hình Client - Server:

- Client: Trình duyệt web (HTML, CSS, JavaScript)
- Server: Django
- Database: PostgreSQL

## 2. Kiến trúc Django (MVT)

- Model: Quản lý dữ liệu (User, Product, Cart, Order)
- View: Xử lý logic và request
- Template: Hiển thị giao diện

## 3. Thành phần hệ thống

### Backend
- Authentication (login/register)
- Product management
- Cart management
- Order processing

### Frontend
- Hiển thị sản phẩm
- Tương tác người dùng
- Form nhập dữ liệu

## 4. Luồng xử lý hệ thống

1. Người dùng gửi request từ trình duyệt
2. Django nhận request và xử lý logic
3. Truy vấn dữ liệu từ database
4. Trả response về giao diện

## 5. Thiết kế dữ liệu

Các bảng chính:
- User
- Product
- Cart
- CartItem
- Order
- OrderItem

## 6. Khả năng mở rộng

- Có thể nâng cấp REST API
- Có thể tích hợp frontend framework
- Có thể triển khai cloud
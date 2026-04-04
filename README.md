# SnackShop - Website Bán Đồ Ăn Vặt

**SnackShop** là dự án xây dựng website bán đồ ăn vặt sử dụng Django và JavaScript, nhằm mô phỏng một hệ thống thương mại điện tử cơ bản.

---

## Giới thiệu
Hệ thống cho phép người dùng trải nghiệm mua sắm trực tuyến mượt mà với các tính năng:
* Xem danh sách và tìm kiếm sản phẩm.
* Quản lý giỏ hàng thông minh.
* Đặt hàng trực tuyến nhanh chóng.
* Giao diện quản trị (Admin) mạnh mẽ để quản lý sản phẩm và đơn hàng.

## Mục tiêu dự án
Xây dựng một website bán đồ ăn vặt hoàn chỉnh với các chức năng cơ bản của một hệ thống thương mại điện tử.

### Đối với người dùng
- [x] Đăng ký / Đăng nhập tài khoản.
- [x] Xem danh sách & chi tiết sản phẩm.
- [x] Tìm kiếm sản phẩm yêu thích.
- [x] Thêm/Cập nhật/Xóa sản phẩm trong giỏ hàng.
- [x] Đặt hàng trực tuyến.

### Đối với quản trị viên (Admin)
- [x] Thêm / Sửa / Xóa sản phẩm.
- [x] Quản lý đơn hàng từ khách hàng.
- [x] Quản lý thông tin người dùng.

---

## Công nghệ sử dụng

| Thành phần | Công nghệ |
| :--- | :--- |
| **Backend** | Django (Python) |
| **Frontend** | HTML, CSS, JavaScript |
| **Database** | PostgreSQL |
| **IDE** | VS Code |
| **Version Control** | Git |

---

## Kế hoạch thực hiện

| Tuần | Nội dung công việc |
| :---: | :--- |
| 1 | Phân tích đề tài, lập kế hoạch |
| 2 | Thiết kế database (ERD), UI |
| 3 | Setup Django, tạo project |
| 4 | Authentication + CRUD sản phẩm |
| 5 | Xây dựng tính năng Giỏ hàng |
| 6 | Xây dựng tính năng Đặt hàng |
| 7 | Hoàn thiện UI & Fix bug |
| 8 | Testing + Viết báo cáo |

---

## Cài đặt và chạy dự án

Dùng các lệnh sau để triển khai dự án ở máy cục bộ:

```bash
# Clone dự án
git clone [https://github.com/THUYNGOC-LTN/SnackShop.git](https://github.com/THUYNGOC-LTN/SnackShop.git)

# Di chuyển vào thư mục
cd SnackShop

# Cài đặt thư viện
pip install -r requirements.txt

# Migrate dữ liệu
python manage.py migrate

# Chạy server
python manage.py runserver

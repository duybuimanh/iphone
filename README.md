# TechStore - Hệ thống bán điện thoại và laptop

Một ứng dụng web e-commerce được xây dựng bằng Laravel để bán điện thoại và laptop.

## Tính năng chính

### Khách hàng
- **Trang chủ**: Hiển thị sản phẩm nổi bật, danh mục sản phẩm
- **Danh sách sản phẩm**: Xem tất cả sản phẩm với bộ lọc và tìm kiếm
- **Chi tiết sản phẩm**: Xem thông tin chi tiết, thông số kỹ thuật
- **Giỏ hàng**: Thêm, sửa, xóa sản phẩm trong giỏ hàng
- **Đặt hàng**: Thanh toán và đặt hàng trực tuyến
- **Tìm kiếm**: Tìm kiếm sản phẩm theo tên, thương hiệu

### Quản lý
- **Quản lý danh mục**: Categories với slug, mô tả
- **Quản lý sản phẩm**: Products với hình ảnh, giá, kho
- **Quản lý đơn hàng**: Orders với trạng thái, thông tin khách hàng
- **Hệ thống giỏ hàng**: Session-based cart system

## Công nghệ sử dụng

- **Backend**: Laravel 12.x
- **Database**: MySQL/SQLite
- **Frontend**: Bootstrap 5, jQuery
- **Icons**: Font Awesome 6

## Cấu trúc Database

### Categories (Danh mục)
- id, name, slug, description, image, is_active

### Products (Sản phẩm)
- id, name, slug, description, specifications
- price, sale_price, stock_quantity
- brand, model, images (JSON)
- is_active, is_featured, category_id

### Orders (Đơn hàng)
- id, order_number, user_id, total_amount, status
- customer_name, customer_email, customer_phone
- shipping_address, notes

### Order Items (Chi tiết đơn hàng)
- id, order_id, product_id, quantity, price, total

## Cài đặt

### Yêu cầu hệ thống
- PHP >= 8.2
- Composer
- MySQL/SQLite
- Node.js & NPM (tùy chọn)

### Các bước cài đặt

1. **Clone project**
```bash
git clone <repository-url>
cd phone-laptop-store
```

2. **Cài đặt dependencies**
```bash
composer install
```

3. **Cấu hình môi trường**
```bash
cp .env.example .env
php artisan key:generate
```

4. **Cấu hình database trong .env**
```env
# Cho MySQL
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=phone_laptop_store
DB_USERNAME=root
DB_PASSWORD=your_password

# Hoặc cho SQLite
DB_CONNECTION=sqlite
```

5. **Tạo database và chạy migration**
```bash
# Tạo database (MySQL)
mysql -u root -p -e "CREATE DATABASE phone_laptop_store CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"

# Chạy migration và seeder
php artisan migrate:fresh --seed
```

6. **Khởi động server**
```bash
php artisan serve
```

Truy cập: http://127.0.0.1:8000

## Dữ liệu mẫu

Hệ thống đã được tạo sẵn dữ liệu mẫu bao gồm:

### Danh mục
- Điện thoại
- Laptop  
- Phụ kiện

### Sản phẩm mẫu
**Điện thoại:**
- iPhone 15 Pro Max
- Samsung Galaxy S24 Ultra
- Xiaomi 14 Ultra

**Laptop:**
- MacBook Pro 16 inch M3 Pro
- Dell XPS 13 Plus
- ASUS ROG Strix G16

## Sử dụng

### Khách hàng
1. Truy cập trang chủ để xem sản phẩm nổi bật
2. Duyệt sản phẩm theo danh mục hoặc tìm kiếm
3. Xem chi tiết sản phẩm và thêm vào giỏ hàng
4. Thanh toán và đặt hàng

### Tính năng nổi bật
- **Responsive Design**: Tương thích mọi thiết bị
- **Search & Filter**: Tìm kiếm và lọc sản phẩm
- **Shopping Cart**: Giỏ hàng với AJAX
- **Order Management**: Quản lý đơn hàng
- **Product Images**: Hỗ trợ nhiều hình ảnh
- **Sale Pricing**: Giá khuyến mãi

## API Routes

### Public Routes
- `GET /` - Trang chủ
- `GET /products` - Danh sách sản phẩm
- `GET /product/{slug}` - Chi tiết sản phẩm
- `GET /category/{slug}` - Sản phẩm theo danh mục

### Cart Routes
- `GET /cart` - Xem giỏ hàng
- `POST /cart/add` - Thêm vào giỏ hàng
- `POST /cart/update` - Cập nhật giỏ hàng
- `POST /cart/remove` - Xóa khỏi giỏ hàng

### Order Routes
- `GET /checkout` - Trang thanh toán
- `POST /orders` - Tạo đơn hàng
- `GET /orders/success/{order}` - Thành công

## Tùy chỉnh

### Thêm sản phẩm mới
```php
Product::create([
    'name' => 'Tên sản phẩm',
    'slug' => 'ten-san-pham',
    'description' => 'Mô tả sản phẩm',
    'price' => 10000000,
    'stock_quantity' => 50,
    'brand' => 'Thương hiệu',
    'model' => 'Model',
    'category_id' => 1,
    'is_active' => true
]);
```

### Thêm danh mục mới
```php
Category::create([
    'name' => 'Tên danh mục',
    'slug' => 'ten-danh-muc',
    'description' => 'Mô tả danh mục',
    'is_active' => true
]);
```

## Bảo mật

- CSRF Protection cho tất cả forms
- SQL Injection protection với Eloquent ORM
- XSS Protection với Blade templating
- Input validation cho tất cả user inputs

## Hiệu năng

- Database indexing cho các trường quan trọng
- Eager loading để tránh N+1 queries
- Pagination cho danh sách sản phẩm
- Session-based cart để giảm database queries

## Hỗ trợ

Nếu gặp vấn đề, vui lòng:
1. Kiểm tra log files trong `storage/logs/`
2. Đảm bảo database connection đúng
3. Kiểm tra PHP version và extensions

## License

Dự án này được phát hành dưới [MIT License](https://opensource.org/licenses/MIT).
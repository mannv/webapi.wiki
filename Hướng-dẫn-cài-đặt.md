### Môi trường
|Service                          |Version                         |
|-------------------------------|-----------------------------|
|MySQL            |8.0            |
|PHP            |7.4            |
|Nginx            |1.21.5            |

### Hướng dẫn build môi trường (docker)
yêu cầu cài 
- **docker** version **19.03.0+** hoặc mới hơn
- **docker-compose** version **1.29.2** hoặc mới hơn

pull source code từ github về, mở terminal, cd tới thư mục docker và chạy lệnh sau

```
docker-compose up -d
```

chờ docker kéo các image về và khởi tạo dự án (sẽ mất 1 khoảng thời gian)

kiểm tra các môi trường docker đã chạy thành công hay chưa, gõ lệnh sau
```
docker-compose ps
```
![image](https://user-images.githubusercontent.com/22742444/149620436-100d57d5-a9d3-49fc-a141-9f3ac2953ad8.png)


### Cài đặt laravel
Hệ thống sử dụng Laravel version 6.x

chạy lệnh sau để ssh vào container php-fpm
```
docker-compose exec php-fpm bash
```

thực hiện các lệnh sau để cài đặt laravel

```
cp -a .env.example .env
composer install
php artisan migrate
```
Danh sách API

![image](https://user-images.githubusercontent.com/22742444/149619926-e37488ce-aa72-4ea1-b4fa-f506fa76abc9.png)

Cấu trúc bảng **users**

![image](https://user-images.githubusercontent.com/22742444/149619992-8b63a9a1-b4e9-4bbb-a539-99aeca859201.png)
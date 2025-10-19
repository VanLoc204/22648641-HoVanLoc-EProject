# EProject

## Xây dựng và Khởi chạy

### Build và chạy containers
```bash
docker compose up --build
```
![Build Docker Compose](./public/image/build_docker_compose_up.png)

### Chạy ở chế độ nền
```bash
docker-compose up -d
```
![Start Containers](./public/image/start_containers_docker.png)

## Kiểm tra trạng thái hệ thống Docker

### Containers đang chạy
![Docker Desktop Containers](./public/image/docker_desktop_running_containers.png)

### Kiểm tra container với lệnh
```bash
docker ps
```
![Docker PS Containers](./public/image/docker_ps_running_containers.png)

## Kiểm tra Cơ sở dữ liệu MongoDB

### Truy cập MongoDB
```bash
docker exec -it mongo mongosh
show dbs
```
![Show Databases](./public/image/show_dbs.png)

## Kiểm thử API với Postman

### CHỨC NĂNG ĐĂNG KÝ: REGISTER
Chạy trên Postman:
![Register Postman](./public/image/register_postman.png)

#### DỮ LIỆU CỦA AUTH TRÊN MONGO
Chạy lệnh để xem dữ liệu auth:
```bash
use auth
db.users.find().pretty()
```
![Register MongoDB](./public/image/register_mongodb.png)

### CHỨC NĂNG ĐĂNG NHẬP: Đăng nhập và nhận Token
Chạy trên Postman:
![Login Postman](./public/image/login_postman.png)

Gắn token trước khi thực hiện các chức năng còn lại:
![Token Header](./public/image/token.png)

### TẠO SẢN PHẨM
![Create Product 1](./public/image/createdProduct1.png)
![Create Product 2](./public/image/createdProduct2.png)

Bearer Token đã được áp dụng:
![Headers](./public/image/headers.png)

### XEM TẤT CẢ SẢN PHẨM
![Get All Products](./public/image/getAllProduct_postman.png)

### MUA SẢN PHẨM
![Buy Product](./public/image/buyProduct.png)

#### DỮ LIỆU PRODUCT TRÊN MONGODB
Chạy lệnh để xem dữ liệu products:
```bash
use products
db.products.find().pretty()
```
![MongoDB Products](./public/image/mongodb_products.png)

#### DỮ LIỆU CỦA ORDER TRÊN MONGODB
Chạy lệnh để xem dữ liệu orders:
```bash
use orders
db.orders.find().pretty()
```
![MongoDB Orders](./public/image/mongodb_orders.png)

## Cấu trúc dự án

```
EProject-Phase-1/
├── api-gateway/          
├── auth/                 
├── product/              
├── order/                
├── utils/                
├── public/               
├── docker-compose.yml    
├── package.json         
└── README.MD            
```

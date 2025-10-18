- docker compose up --build
![alt](./public/image/build_docker_compose_up.png)
- docker-compose up -d
![alt](./public/image/start_containers_docker.png)
- Container
![alt](./public/image/docker_desktop_running_containers.png)
- Kiểm tra container: docker ps
![alt](./public/image/docker_ps_running_containers.png)
- MONGODB: docker exec -it mongo mongosh
- show dbs
![alt](./public/image/show_dbs.png)
- Test postman:
- REGISTER:
- Chạy trên postman:
![alt](./public/image/register_postman.png)
- Dữ liệu trên mongoDB:
- Chạy lệnh "use auth" sau đó chạy "db.users.find().pretty()" để xem dữ liệu auth:
![alt](./public/image/register_mongodb.png)
- LOGIN:
- Chạy trên postman:
![alt](./public/image/login_postman.png)
- CREATE PRODUCT:
- Gắn token:
![alt](./public/image/token.png)
- Tạo sản phẩm:
![alt](./public/image/createdProduct1.png)
![alt](./public/image/createdProduct2.png)
- Bearer Token đã được áp dụng:
![alt](./public/image/headers.png)
- Xem tất cả Product:
![alt](./public/image/getAllProduct_postman.png)
- Mua hàng:
![alt](./public/image/buyProduct.png)
- MongoDB của Products:
- Chạy lệnh "use products" sau đó chạy "db.products.find().pretty()" để xem dữ liệu auth:
![alt](./public/image/mongodb_products.png)
- MongoDB của Orders:
- Chạy lệnh "use orders" sau đó chạy "db.orders.find().pretty()" để xem dữ liệu auth:
![alt](./public/image/mongodb_orders.png)

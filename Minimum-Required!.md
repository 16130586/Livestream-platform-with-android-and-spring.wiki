Setup môi trường cần thiết bao gồm:
    + Redis server - open port: 6379
    + Mysql server - open port: 3306
-> Cài đặt nhanh gọn và dễ tương thích với docker
-> Tải Docker cho win tại: https://download.docker.com/win/stable/Docker%20for%20Windows%20Installer.exe
- Sau khi tải vài cài đặt xong mở cmd: và gõ `docker run hello-world` , nếu hiện thông báo thành công thì tiếp tục các bước sau, nếu không thì cầu nguyện với trời!
    + Sử dụng docker để cấu hình redis và mysql image:
        *`docker run -p 6666:6379 --name redis01 -d redis` - sau khi chạy xong nhớ kiểm tra bằng: `docker ps` để xem image này đã run và open port chưa
        * chuyển cmd vào thư mục docker của project, sau đó gõ `docker run -p 7777:3306 -it -d --name mysql01 -v /mysql01:/var/lib/mysql -e MYSQL_ROOT_PASSWORD=123456 mysql:latest` - sau khi chạy xong nhớ kiểm tra bằng: `docker ps` để xem image này đã run và open port chưa

- Sau đó tải RedisDesktopManager: https://sourceforge.net/projects/redis-desktop-manager.mirror/files/latest/download
  -> connect vào redis: 127.0.0.1, port: 6666
- Sau đó tải Mysql workbrench
  -> connect vào mysql server: 127.0.0.1, port: 7777 [root,123456]






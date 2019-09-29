* Required docker, docker compose:
     + Win 10 - cài đặt tại: https://download.docker.com/win/stable/Docker%20for%20Windows%20Installer.exe
     + Linux base - cài đặt thông qua hướng dẫn của docker, docker compose

Setup môi trường cần thiết bao gồm:
1.   Redis server - open port: 6666 (Redis management tool)
2.   Mysql server - open port: 7777 (Mysql Workbrench tool)
3.   Elastic search - open port: 9200, 9300
4.   Kibana - open port: 5601 (localhost:5601)
5.   Logstash - open port: 3232, 5043, 5044, 9600
* Sử dụng docker-compose để setup môi trường
* Required - first run
    + Trước tiên enable share drive( nếu W10 thì thanh setting, click trái vào Docker Desktop -> chọn settings -> share drives -> tick vào drive nào chứa thư mục gốc của project -> apply -> nhập credentials)
    + Mở cmd, chuyển working directory đến thư mục gốc của project
    + Tại cmd run `docker-compose up` sau đó chờ đến khi mọi thứ đã được run là có thể close command line windows
* Required - not first run
    + Mở cmd run `docker ps -a`
    + Sau đó dựa vào list port ở phần "open port" xem các port trên có bị chiếm bởi container nào
    + Run `docker rm ${ContainerID}` thay "${ContainerId}" bằng "container id" chiếm port 
    -> remove đến khi nào hết thì có thể quay lại phần "first run"




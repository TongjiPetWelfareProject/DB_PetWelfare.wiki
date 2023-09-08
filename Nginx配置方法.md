```nginx
#user  nobody;
worker_processes  1;
#error_log  logs/error.log;
#error_log  logs/error.log  notice;
#error_log  logs/error.log  info;
#pid        logs/nginx.pid;
events {
    worker_connections  1024;
}
http {
    include       mime.types;
    default_type  application/octet-stream;
	sendfile        on;
    #tcp_nopush     on;
	keepalive_timeout  65;
	#gzip  on;
	server {
        listen       3000;# 端口号
        server_name  localhost; #服务器IP
		location / {
            root   C:\\wwwroot\\pet;# 放置由npm run build生成的dist文件夹
            index  index.html index.htm;
			try_files $uri $uri/ /index.html;
        }
		add_header access-control-allow-origin *;# 允许跨域
		client_max_body_size 64M; # 图片上传大小最大为64M
		location /uploads {# 静态图片在服务器上的保存位置，本文件是将图片路由到后端自身的wwwroot文件夹下
		    alias   C:\\Users\\Administrator\\Desktop\\net6.0\\wwwroot\\uploads;
		}
		location /api {
			proxy_pass http://*.*.*.*:*/api;# 后端文件的api地址
			proxy_set_header X-real-ip $remote_addr;
			proxy_set_header Host $http_host;
		}
		error_page   500 502 503 504  /50x.html;
        location = /50x.html {
            root   html;
        }
	}
}
```
配置完成后，
```powershell
taskkill  /im nginx.exe  -f
nginx start
```
前端即可启动
[[Infra] AWS 배포 후 도메인 연결 및 HTTPS 적용, nginx로 리버스 프록시 적용하기](https://cl8d.tistory.com/97)

```vbnet
server {
        listen 80;
        server_name isekai-ssg.shop *.isekai-ssg.shop;
        return 301 https://$host$request_uri;
        }

server {
        # SSL configuration
        
        listen 443 ssl default_server;
        listen [::]:443 ssl default_server;
        #
        root /var/www/html;

        # Add index.php to the list if you are using PHP
        index index.html index.htm index.nginx-debian.html;

        server_name isekai-ssg.shop *.isekai-ssg.shop;
        ssl_certificate /home/ubuntu/certificate.pem;
        ssl_certificate_key /home/ubuntu/private.key;
        ssl_prefer_server_ciphers on;

        location / {
          proxy_pass http://localhost:8000;
          proxy_set_header X-Real_IP $remote_addr;
          proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
          proxy_set_header Host $http_host;
          add_header 'Access-Control-Allow-Origin' '*' always;
          add_header 'Content-Type' 'application/json' always;
        }
				}

```
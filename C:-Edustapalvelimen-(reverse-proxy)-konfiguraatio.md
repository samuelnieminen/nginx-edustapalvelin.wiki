## Luodaan konfiguraatiotiedosto

```
sudo nano /etc/nginx/sites-available/ajopaivakirja

```
server {
    listen 443 ssl;
    server_name ajopaivakirja;

    ssl_certificate /etc/nginx/ssl/nginx-selfsigned.pem;
    ssl_certificate_key /etc/nginx/ssl/nginx-selfsigned.key;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto https;
    }
}

```
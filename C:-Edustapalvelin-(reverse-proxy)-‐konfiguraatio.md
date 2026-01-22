# Luodaan konfiguraatiotiedosto

```
sudo nano /etc/nginx/sites-available/ajopaivakirja

```
## Konfiguraatiotiedoston sisältö

```
server {
    listen 443;
    server_name ajopaivakirja;

    ssl_certificate /etc/ssl/localcerts/nginx.pem;
    ssl_certificate_key /etc/ssl/localcerts/nginx.key;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

## Asetusten käyttöönotto

```
sudo ln -s /etc/nginx/sites-available/example.fi /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx

```
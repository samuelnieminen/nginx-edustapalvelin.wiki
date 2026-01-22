## Pikakuvake, testaus ja uudelleenkäynnistys

```
sudo ln -s /etc/nginx/sites-available/ajopaivakirja /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```
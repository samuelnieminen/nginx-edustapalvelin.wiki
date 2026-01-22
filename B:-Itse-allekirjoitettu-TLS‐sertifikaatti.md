## Asenna open ssl

```
sudo apt install openssl
```

## Luo hakemisto

```
sudo mkdir -p /etc/nginx/ssl
cd /etc/nginx/ssl

```

## Luo avain ja sertifikaatti (365 päivää)

```
sudo openssl req -x509 -nodes -days 365 \
  -newkey rsa:2048 \
  -keyout nginx-selfsigned.key \
  -out nginx-selfsigned.crt
```
Voit vastata oletusasetuksin aukeneviin kysymyksiin


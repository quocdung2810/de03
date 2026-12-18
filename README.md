# de03 - PHP Bookstore

## Chay local (Docker)
```
docker compose up -d --build
```
Mo http://localhost:8080 (Nginx + PHP 5.6 + MySQL 8, du lieu luu trong volume `dbdata`).

## Deploy
Push hoac merge Pull Request vao nhanh `main` -> GitHub Actions tu dong:
1. Kiem tra cu phap PHP
2. Tao `config.php` tu GitHub Secret `HOSTING_PASSWORD`
3. Upload qua FTP len InfinityFree: http://quocdung.free.nf/de03/

# 🚀 ERPNext Production Setup on Docker - Full Installation Guide

## Requirements

| Requirement | Version |
|------------|--------|
| Docker | 20.10+ |
| Docker Compose | 2.0+ |
| RAM | Minimum 4 GB |
| Disk | Minimum 50 GB |

---

## Step 1: Install Docker

```bash
sudo apt update && sudo apt upgrade -y

curl -fsSL https://get.docker.com | sh

sudo usermod -aG docker $USER
newgrp docker

docker --version
docker compose version
```

---

## Step 2: Clone Repository

```bash
git clone https://github.com/frappe/frappe_docker
cd frappe_docker
```

---

## Step 3: Setup `.env`

```bash
cp example.env .env
nano .env
```

### Final `.env`:

```env
# ERPNext version
ERPNEXT_VERSION=v16.11.0

# Database password
DB_PASSWORD=123

# Internal DB (leave empty)
DB_HOST=
DB_PORT=

# Redis services
REDIS_CACHE=redis://redis-cache:6379
REDIS_QUEUE=redis://redis-queue:6379
REDIS_SOCKETIO=redis://redis-queue:6379

# Site routing
SITES_RULE=*
ROUTER=nginx

# SSL (optional)
LETSENCRYPT_EMAIL=mail@example.com

# Site name
FRAPPE_SITE_NAME_HEADER=localhost

# Ports
HTTP_PUBLISH_PORT=8000
HTTPS_PUBLISH_PORT=443

# Proxy settings
UPSTREAM_REAL_IP_ADDRESS=127.0.0.1
UPSTREAM_REAL_IP_HEADER=X-Forwarded-For
UPSTREAM_REAL_IP_RECURSIVE=off

# Nginx settings
PROXY_READ_TIMEOUT=120
CLIENT_MAX_BODY_SIZE=50m

# Hosts
NGINX_PROXY_HOSTS=localhost
```

---

## Step 4: Fix compose.yaml

```bash
sed -i 's/"8000:8000"/"8000:8080"/' compose.yaml
sed -i 's/MYSQL_ROOT_PASSWORD=.*/MYSQL_ROOT_PASSWORD=123/' compose.yaml
```

---

## Step 5: Run Containers

```bash
docker compose up -d
sleep 30
docker ps
```

---

## Step 6: Create Site

```bash
docker exec -it frappe_docker-backend-1 bash
cd /home/frappe/frappe-bench

bench new-site localhost   --mariadb-root-password 123   --admin-password admin123   --mariadb-user-host-login-scope='%'

bench --site localhost install-app erpnext
bench --site localhost migrate
bench use localhost

exit
```

---

## Step 7: Access System

http://localhost:8000

Username: Administrator  
Password: admin123

---

## Useful Commands

```bash
docker logs frappe_docker-backend-1 --tail 50
docker exec -it frappe_docker-backend-1 bash
docker compose down
docker compose up -d
docker exec frappe_docker-backend-1 bench --site localhost backup
docker exec frappe_docker-backend-1 bench --site localhost set-admin-password newpassword
```

---

## Troubleshooting

### Port Issue
```bash
grep -A4 ports compose.yaml
```

### DB Access Issue
```bash
docker exec frappe_docker-mariadb-1 mysql -uroot -p123 -e "SELECT User, Host FROM mysql.user;"
```

---

## Production Notes

Update `.env`:

```env
FRAPPE_SITE_NAME_HEADER=yourdomain.com
DB_PASSWORD=STRONG_PASSWORD
```

- Enable HTTPS
- Open ports 80 & 443
- Use strong passwords
- Setup backups
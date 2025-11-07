
**Meta-Network** is a lightweight social network written in PHP, using MySQL/MariaDB, Bootstrap 3, and Vue.js 2. This guide shows how to install and harden the stack, configure NGINX/PHP-FPM, import your database, and run Meta-Network in production with HTTPS.

---

## 0) Quick Overview

You’ll set up:

- **System Packages**: nginx, php8.2-fpm + extensions, mariadb-server
- **Web Server**: NGINX with secure headers, pretty URLs, upload protection, rate limiting
- **PHP**: PHP-FPM tuned (error logging, secure sessions, upload limits)
- **Database**: DATABASE `network` (utf8mb4), least-privilege user, import schema & data
- **App**: code in `/var/www/Meta-Network`, public web root `/var/www/Meta-Network/public`
- **Uploads**: separate avatars/posts directories, only writable by web user
- **HTTPS**: self-signed certificates (or Certbot/Let’s Encrypt in production)
- **FIREWALLS**: UFW firewall rules for SSH+HTTP(S) and ModSecurity WAF with OWASP CRS

---

## 1) System Preparation

```bash
# Update and install base packages
sudo apt update
sudo apt install -y nginx mariadb-server \
    php8.2-fpm php8.2-cli php8.2-mbstring php8.2-xml php8.2-gd \
    php8.2-curl php8.2-zip php8.2-mysql php8.2-intl gnupg2 curl lsb-release ca-certificates

# Enable services on boot
sudo systemctl enable --now nginx mariadb php8.2-fpm

# Secure DB Installstion
sudo mysql_secure_installation
(create secure password)
```

**Why these packages?**

- **php8.2-mbstring**, **xml**, **gd**, **intl** support string, XML, image ops, date locales.
- **php8.2-mysql** provides `PDO` + `mysqli`.

---

## 2) Deploy Code (Git Clone)

```bash
# Create app directory
sudo mkdir -p /var/www/
cd /var/www/
sudo git clone https://github.com/VladyslavRovnyi/Meta-Network.git
sudo chown $USER:www-data /var/www/Meta-Network
# Verify
ls -l
```

```bash
# Change the password
sudo nano /var/www/Meta-Network/src/config/config.php
```

---

## 3) Upload Directories Permissions

```bash
# Only www-data can write, others read
sudo chown -R www-data:www-data /var/www/Meta-Network/public/uploads
sudo find /var/www/Meta-Network -type d -exec chmod 755 {} \;
sudo find /var/www/Meta-Network -type f -exec chmod 644 {} \;
```

**Reasoning:**

- Code is read-only; upload folders writable only by the web server reduces risk.

---

## 4) Database Setup

```bash
# Create 'NETWORK' DB
mysql -u root -p -e "CREATE DATABASE IF NOT EXISTS NETWORK CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
```

### 4.1) Import Schema & Data

```bash
mysql -u root -p NETWORK < /var/www/Meta-Network/install/network_schema_ddl.sql
mysql -u root -p NETWORK < /var/www/Meta-Network/install/network_schema_dml.sql
```

Verify:

```bash
mysql -u root -p -e "USE NETWORK; SHOW TABLES;"
```

**Reasoning:** dedicated DB user confines the app’s permissions.

---

## 5) Generate Self-Signed SSL Certificate

```bash
sudo openssl req -x509 -nodes -days 365 \
  -newkey rsa:2048 \
  -keyout   /etc/ssl/private/nginx-selfsigned.key \
  -out      /etc/ssl/certs/nginx-selfsigned.crt
```

---

## 6) NGINX Configuration

### 6.1) Global Rate Limit & Upload Size

Edit `/etc/nginx/nginx.conf` inside `http { ... }`:

```nginx
    client_max_body_size 5m;
    limit_req_zone $binary_remote_addr zone=api:10m rate=30r/m;
```

### 6.2) Site Block

Update `/etc/nginx/conf.d/default.conf` with:

```nginx
# HTTP -> HTTPS redirect
server {
    listen 80 default_server;
    server_name _;
    return 301 https://$host$request_uri;
}

# HTTPS server
server {
    listen 443 ssl default_server;
    http2 on;
    server_name _;

    root  /var/www/Meta-Network/public;
    index index.php index.html;
    charset utf-8;
    autoindex off;

    # SSL cert
    ssl_certificate      /etc/ssl/certs/nginx-selfsigned.crt;
    ssl_certificate_key  /etc/ssl/private/nginx-selfsigned.key;
    ssl_protocols        TLSv1.2 TLSv1.3;
    ssl_ciphers          HIGH:!aNULL:!MD5;
    ssl_prefer_server_ciphers on;
    ssl_session_cache    shared:SSL:10m;
    ssl_session_timeout  10m;

	# HTTP Strict Transport Security
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;

    # Security headers
    add_header X-Frame-Options DENY always;
    add_header X-Content-Type-Options nosniff always;
    add_header Referrer-Policy strict-origin-when-cross-origin always;
    add_header Permissions-Policy "geolocation=(), microphone=(), camera=()" always;

    # Legacy /public
    location ~ ^/public/(.*)$ { return 302 /$1$is_args$args; }

    # Front controller
    location / { try_files $uri $uri/ @router; }
    location @router {
        rewrite ^/([^/]+)/?$         /index.php?page=$1            last;
        rewrite ^/([^/]+)/([^/]+)/?$ /index.php?page=$1&guid=$2    last;
    }

    # PHP-FPM
    location ~ \.php$ {
        try_files $uri =404;
        include fastcgi_params;
        fastcgi_pass unix:/run/php/php8.2-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_hide_header X-Powered-By;
        fastcgi_intercept_errors on;
        
        # Basic rate limit: 30 req/min per IP
        limit_req zone=api burst=20 nodelay;
        limit_req_status 429;
    }

    # Uploads: avatars & posts
    location /uploads/avatars/ {
        alias /var/www/Meta-Network/public/uploads/avatars/;
        access_log off; expires 30d;
        add_header Cache-Control "public, no-transform";
        location ~ \.php$ { return 404; }
        limit_except GET HEAD { deny all; }
    }
    location /uploads/posts/ {
        alias /var/www/Meta-Network/public/uploads/posts/;
        access_log off; expires 30d;
        add_header Cache-Control "public, no-transform";
        location ~ \.php$ { return 404; }
        limit_except GET HEAD { deny all; }
    }

    # Static assets
    location ~* \.(?:css|js|jpg|jpeg|gif|png|ico|svg|webp|woff2?|ttf|eot)$ {
        expires 30d; add_header Cache-Control "public, no-transform"; access_log off;
    }

    # Block sensitive files
    location ~ /\.(?!well-known) { deny all; }
    location ~* \.(?:sql|ini|log|sh|bat|cmd|ps1|config|ya?ml|lock|swp|bak|old|dist)$ { deny all; }

    access_log  /var/log/nginx/meta_access.log;
    error_log   /var/log/nginx/meta_error.log;
}
```

Enable & reload:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

**Reasoning:**

- Rate limiting and upload size align with PHP.
- Secure headers, no PHP in upload dirs.

---

## 7) PHP-FPM Production Settings

Edit `/etc/php/8.2/fpm/php.ini`, uncomment:

```ini
; Errors & logging
display_errors = Off
display_startup_errors = Off
log_errors = On
error_log = /var/log/php8.2-fpm.log

; Sessions
session.use_strict_mode = 1
session.cookie_httponly = 1
session.cookie_samesite = Lax
session.cookie_secure = 1

; Upload limits
file_uploads = On
upload_max_filesize = 5M
post_max_size = 8M

; Extentions
extension=mysqli
extension=pdo_mysql
```

Reload:

```bash
sudo systemctl reload php8.2-fpm
```

---

## 8) Firewall (UFW)

```bash
sudo apt install -y ufw
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow ssh
sudo ufw allow http
sudo ufw allow https
sudo ufw enable
```

---

## 9) Web Application Firewall: ModSecurity

This section adds **ModSecurity v3** + the **ModSecurity‑nginx** connector and the **OWASP Core Rule Set (CRS)** on Debian 12.

### 9.1 Install build packages

```bash
sudo apt-get update
sudo apt-get install -y git g++ apt-utils autoconf automake build-essential   libcurl4-openssl-dev libgeoip-dev liblmdb-dev libpcre2-dev libtool   libxml2-dev libyajl-dev pkgconf zlib1g-dev
```

### 9.2 Build & install ModSecurity (core library)

```bash
cd /usr/local/src
git clone --recursive https://github.com/owasp-modsecurity/ModSecurity ModSecurity
cd ModSecurity
sudo git submodule init
sudo git submodule update
sudo ./build.sh
sudo ./configure --with-pcre2
sudo make
sudo make install
```

### 9.3 Build the NGINX connector as a dynamic module

```bash
cd ~
sudo mkdir -p /usr/local/src/cpg
cd /usr/local/src/cpg
sudo git clone https://github.com/SpiderLabs/ModSecurity-nginx

DOWNLOAD YOUR VERSION OG NGINX (for me it is: "1.28.0")
sudo wget http://nginx.org/download/nginx-1.28.0.tar.gz
sudo tar -xvzf nginx-1.28.0.tar.gz

cd nginx-1.28.0/
sudo ./configure --with-compat --with-openssl=/usr/include/openssl/   --add-dynamic-module=/usr/local/src/cpg/ModSecurity-nginx
sudo make modules
sudo mkdir -p /etc/nginx/modules
sudo cp objs/ngx_http_modsecurity_module.so /etc/nginx/modules/
```

### 9.4 Enable the module in NGINX

Edit `/etc/nginx/nginx.conf` and add **above** the first `events {}`:

```nginx
load_module modules/ngx_http_modsecurity_module.so;
```

Create a config directory:

```bash
sudo mkdir -p /etc/nginx/modsec
```

### 9.5 Install the OWASP Core Rule Set (CRS)

```bash
cd /usr/local/src
sudo git clone https://github.com/coreruleset/coreruleset /opt/coreruleset
sudo mv /opt/coreruleset/crs-setup.conf.example /opt/coreruleset/crs-setup.conf
sudo mv /opt/coreruleset/rules/REQUEST-900-EXCLUSION-RULES-BEFORE-CRS.conf.example         /opt/coreruleset/rules/REQUEST-900-EXCLUSION-RULES-BEFORE-CRS.conf
```

Copy base ModSecurity files (using the path from step 11.2):

```bash
sudo cp /usr/local/src/ModSecurity/unicode.mapping /etc/nginx/modsec
sudo cp /usr/local/src/ModSecurity/modsecurity.conf-recommended /etc/nginx/modsec/modsecurity.conf
```

Edit `/etc/nginx/modsec/modsecurity.conf` and **enable blocking mode**:

```ini
SecRuleEngine On
```

Create `/etc/nginx/modsec/main.conf` including CRS:

```bash
sudo tee /etc/nginx/modsec/main.conf > /dev/null <<'EOF'
Include /etc/nginx/modsec/modsecurity.conf
Include /opt/coreruleset/crs-setup.conf
Include /opt/coreruleset/rules/*.conf
EOF
```

### 9.6 Enable ModSecurity in your virtual host

Inside your HTTPS `/etc/nginx/conf.d/default.conf` in `server { ... }` block (Meta‑Network site config), add:

```nginx
modsecurity on;
modsecurity_rules_file /etc/nginx/modsec/main.conf;
```

Then test and reload NGINX:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

### 9.7 Smoke‑test

Open your site and try a test payload that should be blocked by CRS, for example:

```
https://your-domain/?<script>alert(1)</script>
```

A **403 Forbidden** indicates ModSecurity is working (switch to `SecRuleEngine DetectionOnly` during tuning to observe without blocking).


---

## Screenshots:

![alt text](https://i.imgur.com/awLgovq.png)

![alt text](https://i.imgur.com/76unOjl.png)

![alt text](https://i.imgur.com/03aLdrf.png)

![alt text](https://i.imgur.com/dPX8lv9.png)

![alt text](https://i.imgur.com/zFe7KYi.png)

![alt text](https://i.imgur.com/XrClwtE.png)

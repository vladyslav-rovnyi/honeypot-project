
_A lightweight “Admin Utilities” micro‑app that looks useful to visitors, while quietly recording activity for analysis. This guide covers deployment on Nginx + PHP‑FPM, plus log collection with Filebeat/Elastic. No page, header, or response string discloses that this is a trap; everything presents as a normal diagnostics/admin tool._

---

## 1) App structure

```bash
# base path
sudo mkdir -p /var/www/Meta-Network/{public,public/lib,public/tools,public/api,var}
sudo chown -R www-data:www-data /var/www/Meta-Network

# app activity log (neutral name)
sudo touch /var/www/Meta-Network/var/activity.log
sudo chown www-data:www-data /var/www/Meta-Network/var/activity.log
```

**What the user sees**

- A tiny “Meta Tools” admin page with Login, Account, Posts, Upload, and a JSON diagnostics API.
- Normal‑looking messages: _“Invalid credentials”_, _“Saved”_, _“Operational”_.
- Subtle latency and stable IDs to feel real; no words like “honeypot”, “trap”, or “bait”.

---

## 2) PHP code (drop‑in)

> Place files under `/var/www/Meta-Network/public`.

### 2.1 `public/lib/logger.php`

```php
<?php
// Minimal, fast JSONL logger. No tell-tale prefixes.
function mt_log(string $type, array $data = []): void {
    // From /public/lib -> go up two levels to project root (/var/www/Meta-Network)
    $rootDir = dirname(__DIR__, 2);
    $varDir  = $rootDir . '/var';
    $logFile = $varDir . '/activity.log';

    // Ensure folder exists (first run)
    if (!is_dir($varDir)) {
        @mkdir($varDir, 0775, true);
    }

    $ip     = $_SERVER['REMOTE_ADDR']      ?? '';
    $ua     = $_SERVER['HTTP_USER_AGENT']  ?? '';
    $path   = $_SERVER['REQUEST_URI']      ?? '';
    $method = $_SERVER['REQUEST_METHOD']   ?? '';
    $rid    = $_SERVER['HTTP_X_REQUEST_ID'] ?? bin2hex(random_bytes(8));

    $rec = [
        'ts'     => date('c'),
        'type'   => $type,   // e.g., login_attempt, upload_try, post_create
        'ip'     => $ip,
        'ua'     => $ua,
        'path'   => $path,
        'method' => $method,
        'rid'    => $rid,
        'data'   => $data,
    ];

    $line = json_encode($rec, JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE) . "\n";
    $ok = @file_put_contents($logFile, $line, FILE_APPEND | LOCK_EX);

    // If writing fails, surface it to the PHP error log to debug perms/paths quickly
    if ($ok === false) {
        error_log("mt_log: failed to write to $logFile");
    }
}
```

### 2.2 `public/tools/index.php`

```php
<?php header('Content-Type: text/html; charset=utf-8'); ?>
<!doctype html>
<html>
<head>
  <meta charset="utf-8"/>
  <title>Meta Tools • Admin Utilities</title>
  <meta name="viewport" content="width=device-width,initial-scale=1"/>
  <style>body{font-family:system-ui,Segoe UI,Roboto,Arial;margin:2rem;line-height:1.4}a{color:#0645ad}</style>
</head>
<body>
  <h1>Meta Tools</h1>
  <p>Lightweight admin utilities for diagnostics and content maintenance.</p>
  <ul>
    <li><a href="/tools/login">Login</a></li>
    <li><a href="/tools/account">Account</a></li>
    <li><a href="/tools/posts">Posts</a></li>
    <li><a href="/tools/upload">Upload</a></li>
  </ul>
  <p>API: <a href="/api/diag">/api/diag</a></p>
</body>
</html>
```

### 2.3 `public/tools/login.php`

```php
<?php
require_once __DIR__.'/../lib/logger.php';
// Slow and steady to feel real
usleep(random_int(200_000, 900_000));
if($_SERVER['REQUEST_METHOD']==='POST'){
    $u = $_POST['username'] ?? '';
    $p = $_POST['password'] ?? '';
    mt_log('login_attempt', ['u'=>$u,'p'=>$p]);
    http_response_code(200);
    echo "Invalid credentials.";
    exit;
}
?><!doctype html>
<html><body>
<h2>Login</h2>
<form method="POST">
  <input name="username" placeholder="Username"><br>
  <input name="password" placeholder="Password" type="password"><br>
  <button>Sign in</button>
</form>
</body></html>
```

### 2.4 `public/tools/upload.php`

```php
<?php
require_once __DIR__.'/../lib/logger.php';
if($_SERVER['REQUEST_METHOD']==='POST' && !empty($_FILES['file'])){
    $f = $_FILES['file'];
    mt_log('upload_try', ['name'=>$f['name'] ?? '', 'type'=>$f['type'] ?? '', 'size'=>(int)($f['size'] ?? 0)]);
    echo "Upload received for review."; // no real storage
    exit;
}
?><!doctype html>
<html><body>
<h2>Upload</h2>
<form method="POST" enctype="multipart/form-data">
  <input type="file" name="file">
  <button>Upload</button>
</form>
</body></html>
```

### 2.5 `public/tools/posts.php`

```php
<?php
require_once __DIR__.'/../lib/logger.php';
if($_SERVER['REQUEST_METHOD']==='POST'){
    $content = (string)($_POST['content'] ?? '');
    mt_log('post_create', ['len'=>strlen($content)]);
    echo "Saved.";
    exit;
}
?><!doctype html>
<html><body>
<h2>Posts</h2>
<form method="POST">
  <textarea name="content" rows="6" cols="60" placeholder="Write..."></textarea><br>
  <button>Publish</button>
</form>
</body></html>
```

### 2.6 `public/tools/account.php`

```php
<?php
require_once __DIR__.'/../lib/logger.php';
mt_log('account_view', ['cookie'=>($_SERVER['HTTP_COOKIE'] ?? '') !== '' ? 'present' : 'absent']);
header('Content-Type: application/json');
echo json_encode([
  'user'=>'admin',
  'role'=>'owner',
  'notice'=>'Settings are managed centrally.',
], JSON_UNESCAPED_SLASHES);
```

### 2.7 `public/api/diag.php`

```php
<?php
require_once __DIR__.'/../lib/logger.php';
header('Content-Type: application/json');
usleep(random_int(100_000, 400_000));
$rid = bin2hex(random_bytes(6));
mt_log('diag_hit', ['rid'=>$rid,'q'=>$_GET]);
echo json_encode([
  'status'=>'ok',
  'uptime'=>rand(1200, 32000),
  'debug_id'=>$rid,
  'links'=>[
    '/tools'=>'Admin Tools',
    '/tools/login'=>'Login',
    '/tools/upload'=>'Upload'
  ]
], JSON_UNESCAPED_SLASHES);
```

---

## 3) Nginx configuration

> Edit your site conf (e.g., `/etc/nginx/conf.d/meta-tools.conf`). All names are neutral; nothing reveals a trap.

### 3.1 Separate access log and realistic format

Add to the `http {}` block in `/etc/nginx/nginx.conf`:

```nginx
log_format metatools '$remote_addr - $remote_user [$time_local] "$request" '
                     '$status $body_bytes_sent "$http_referer" "$http_user_agent" '
                     'rt=$request_time ua="$upstream_addr" req_id=$request_id';
                     
# Basic rate limiting to pace brute force without blocking                    
limit_req_zone $binary_remote_addr zone=mt_rl:10m rate=10r/s;
```

Inside your TLS `server {}` block:

```nginx
# -----------------------
# Public utilities redirects
# -----------------------
location = /admin          { return 302 /tools/; }
location = /phpmyadmin     { return 302 /tools/login; }
location = /server-status  { return 302 /api/diag; }

# -----------------------
# Tools (PHP) - handles pretty URLs like /tools/account
# -----------------------
# Match explicit .php files
location ~ ^/tools/(.+\.php)$ {
    include fastcgi_params;
    fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    fastcgi_pass unix:/run/php/php8.2-fpm.sock;
}

# Match pretty URLs without .php (e.g., /tools/account)
location ~ ^/tools/([a-zA-Z0-9_-]+)$ {
    include fastcgi_params;
    fastcgi_param SCRIPT_FILENAME $document_root/tools/$1.php;
    fastcgi_pass unix:/run/php/php8.2-fpm.sock;
}

# Fallback for /tools/ (index page)
location /tools/ {
    index index.php;
    try_files $uri /tools/index.php;
    include fastcgi_params;
    fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    fastcgi_pass unix:/run/php/php8.2-fpm.sock;
}

# -----------------------
# JSON diagnostics API
# -----------------------
location /api/diag {
    include fastcgi_params;
    fastcgi_param SCRIPT_FILENAME /var/www/Meta-Network/public/api/diag.php;
    fastcgi_pass unix:/run/php/php8.2-fpm.sock;
    add_header X-Powered-By "PHP/5.6"; # looks legacy
}

# -----------------------
# Rate limiting for login
# -----------------------
location /tools/login {
    limit_req zone=mt_rl burst=20 nodelay;
    include fastcgi_params;
    fastcgi_param SCRIPT_FILENAME $document_root/tools/login.php;
    fastcgi_pass unix:/run/php/php8.2-fpm.sock;
}

# -----------------------
# App-specific access log
# -----------------------
access_log /var/log/nginx/access_metatools.log metatools;

```

Reload Nginx:

```bash
sudo nginx -t && sudo systemctl reload nginx
```

---

## 4) Log collection (Filebeat)

> Two files to collect: the **Nginx access log** and the **app JSON activity log**. Start with **Basic mode** (no pipelines). Add **Enhanced mode** later if you want structured fields.

### 4.1 Basic mode — no pipelines (works everywhere)

`/etc/filebeat/filebeat.yml` additions:

```yaml
filebeat.inputs:
  - type: filestream
    id: nginx-metatools
    enabled: true
    paths: ["/var/log/nginx/access_metatools.log"]
    tags: ["meta-tools","nginx"]

  - type: filestream
    id: app-metatools
    enabled: true
    paths: ["/var/www/Meta-Network/var/activity.log"]
    tags: ["meta-tools","app"]
```

Restart Filebeat:

```bash
sudo systemctl restart filebeat
```

**Kibana → Discover**

- Data view: `filebeat-*`
- Fields you will definitely have: `@timestamp`, `message`, `log.file.path`, `host.name`, `agent.*`, `input.type`.

**Quick searches (KQL):**

```
log.file.path : "/var/log/nginx/access_metatools.log"
log.file.path : "/var/www/Meta-Network/var/activity.log"
message : "GET" OR message : "POST"
message : "login" OR message : "upload" OR message : "diag"
```

### 4.2 Enhanced mode — structured fields (optional)

If you want first‑class fields like `source.ip`, `http.request.method`, `user_agent.name`, etc., add ingest pipelines.

**Create pipelines (Kibana → Dev Tools → Console):**

**App JSON lines → `mt-app-json`**

```json
PUT _ingest/pipeline/mt-app-json
{
  "processors": [
    { "json": { "field": "message", "target_field": "mt" }},
    { "set":  { "field": "@timestamp", "value": "{{mt.ts}}" }},
    { "rename": { "field": "mt.ip", "target_field": "source.ip", "ignore_missing": true }},
    { "rename": { "field": "mt.ua", "target_field": "user_agent.original", "ignore_missing": true }},
    { "rename": { "field": "mt.path", "target_field": "url.path", "ignore_missing": true }},
    { "rename": { "field": "mt.method", "target_field": "http.request.method", "ignore_missing": true }},
    { "rename": { "field": "mt.type", "target_field": "event.action", "ignore_missing": true }},
    { "user_agent": { "field": "user_agent.original", "target_field": "user_agent" }},
    { "geoip": { "field": "source.ip", "target_field": "source.geo", "ignore_missing": true }},
    { "set": { "field": "event.dataset", "value": "metatools.app" }},
    { "remove": { "field": "mt", "ignore_missing": true }}
  ]
}
```

**Nginx access → `mt-nginx`**

```json
PUT _ingest/pipeline/mt-nginx
{
  "processors": [
    {
      "grok": {
        "field": "message",
        "patterns": [
          "%{IPORHOST:source.ip} - %{DATA:nginx.user} \\[%{HTTPDATE:nginx.time_local}\\] \"%{WORD:http.request.method} %{DATA:url.original} HTTP/%{NUMBER:http.version}\" %{INT:http.response.status_code} %{INT:http.response.body.bytes} \"%{DATA:http.request.referrer}\" \"%{DATA:user_agent.original}\" rt=%{NUMBER:nginx.request_time:float} ua=\"%{DATA:nginx.upstream_addr}\" req_id=%{DATA:nginx.request_id}"
        ]
      }
    },
    {
      "date": {
        "field": "nginx.time_local",
        "formats": ["dd/MMM/yyyy:H:m:s Z"]
      }
    },
    { "uri_parts": { "field": "url.original", "target_field": "url" }},
    { "user_agent": { "field": "user_agent.original", "target_field": "user_agent" }},
    { "geoip": { "field": "source.ip", "target_field": "source.geo", "ignore_missing": true }},
    { "set": { "field": "event.dataset", "value": "metatools.nginx" }}
  ]
}

```

**Attach pipelines in Filebeat inputs:**

```yaml
filebeat.inputs:
  - type: filestream
    id: nginx-metatools
    paths: ["/var/log/nginx/access_metatools.log"]
    tags: ["meta-tools","nginx"]
    pipeline: mt-nginx

  - type: filestream
    id: app-metatools
    paths: ["/var/www/Meta-Network/var/activity.log"]
    tags: ["meta-tools","app"]
    pipeline: mt-app-json
```

Restart Filebeat again:

```bash
sudo systemctl restart filebeat
```

_(If old data needs enrichment, run an `update_by_query` with `?pipeline=mt-app-json` or `mt-nginx` on the target indices.)_

---

## 5) Sanity tests

```bash
# JSON diagnostics
curl -k https://localhost/api/diag

# UI pages
curl -k https://localhost/tools/login -d "username=admin&password=1234"
curl -k https://localhost/tools/upload -F file=@/etc/hosts
curl -k https://localhost/tools/account
```

**On the server:**

```bash
# Nginx logs
sudo tail -n 5 /var/log/nginx/access_metatools.log

# App JSON activity
sudo tail -n 5 /var/www/Meta-Network/var/activity.log
```

**In Kibana (Basic mode):**

- Try searches like:  
    `log.file.path : "/var/log/nginx/access_metatools.log"`  
    `log.file.path : "/var/www/Meta-Network/var/activity.log"`  
    `message : "login_attempt" OR message : "upload_try" OR message : "diag_hit"`

**In Kibana (Enhanced mode):**

- Build Lens visuals with: `source.ip`, `http.request.method`, `url.path`, `event.action`, `user_agent.*`, `http.response.status_code`, etc.


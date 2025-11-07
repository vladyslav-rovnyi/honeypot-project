
## 1) Objective
Import and analyze the Apache **access log** in Elastic Stack, identify malicious activity, and present evidence (queries + screenshots) with a concise conclusion.

**Result (preview):** Evidence supports an **automated SQL injection reconnaissance** using **sqlmap** and scripted probing via **curl** within the window **Jun 25, 2025 10:45:00 — 11:34:57 (auto minute interval)**.

---

## 2) Environment & Data
- **Ingestion:** Kibana → Analytics → Discover → **Upload file**  
- **Index/Data view:** `resitlog`  
- **Parsed fields observed:** `@timestamp`, `source.address`, `http.request.method`, `url.original`, `http.response.status_code`, `user_agent.original`

---

## 3) Queries Run (KQL) & Evidence

### 3.1 Error focus (bursts of 4xx/5xx)
```kql
http.response.status_code >= 400
```
**Observed:** 498 documents in the selected window.  

![Fig. 1 — Errors ≥ 400](https://i.imgur.com/IusUlEX.png)

---

### 3.2 Admin & auth surface reconnaissance
```kql
url.original : "/admin*" OR url.original : "/login*"
```
**Observed:** 147 documents with mixed 200/302/404 statuses against `/admin` and `/login`.  

![Fig. 2 — Admin/Login probing](https://i.imgur.com/MWZOPgj.png)

---

### 3.3 Tool fingerprints — curl
```kql
user_agent.original : "curl/*"
```
**Observed:** 122 documents; scripted requests to paths like `/checkout`, `/images/logo.png`, `/products`, `/about.html`, etc.  

![Fig. 3 — curl activity](https://i.imgur.com/dlCUKwf.png)

---

### 3.4 Tool fingerprints — sqlmap
```kql
user_agent.original : "sqlmap*"
```
**Observed:** 142 documents targeting parameterized endpoints (e.g., `/products?id=...`, `/login`, `/contact`).  

![Fig. 4 — sqlmap activity](https://i.imgur.com/pooFyb2.png)

---

### 3.5 Parameterized targets (SQLi surface)
**Tip:** In KQL, `?` is a single-character wildcard. To search for a literal `?`, escape it:
```kql
url.original : "*\?*"
```
Autocomplete shows typical test cases on `/search` and `/products` with encoded payloads:
- `/search?q=hats`, `/search?q=jackets`, `/search?q=watch`, …  
- `/products?id=%27%20OR%201%3D1%20LIMIT%201--`, `/products?id=12`, …

![Fig. 5 — `/search` suggestions](https://i.imgur.com/BkMgMNr.png)  

![Fig. 6 — `/products` suggestions](https://i.imgur.com/nge70Ps.png)

A focused view on `/products` in this time window returns a handful of hits (5 documents shown below).  
```kql
url.original : "/products"
```

![Fig. 7 — `/products*` results](https://i.imgur.com/aPAruUS.png)

---

## 4) Dashboard Overview (your final visuals)
The consolidated Kibana dashboard shows:
- **Timeline of requests** with clear bursts during the investigation window.
- **Top attacking IPs (errors only):** distribution dominated by **Other** due to many low-volume sources aggregated, with several notable IPs visible.
- **Most targeted paths:** frequent hits on `/contact`, `/faq`, `/images/logo.png`, `/checkout`, `/about.html`, `/index.html`, `/blog`, as well as **parameterized** routes like `/products?id=…` and `/search?q=…`.

![Fig. 9 — Dashboard overview](https://i.imgur.com/cPNfXtP.png)


---
## 5) Findings
- **Attack type:** Automated **SQL injection reconnaissance** +
  **path enumeration**.  
- **Indicators:**
  - Multiple requests with **`user_agent.original = "sqlmap/1.5.2"`** to queryable endpoints.  
  - Scripted activity via **`curl/7.58.0`** across public and sensitive paths.  
  - Concentrated **4xx** spikes (Fig. 1) within **Jun 25, 2025 10:45:00 — 11:34:57 (auto minute interval)**.  
  - Heavy hits on **admin/auth** endpoints (Fig. 2).  
  - Presence of parameterized targets and encoded payload patterns (Figs. 5–7).

**Assessment:** The pattern, tool UAs, and parameter focus are inconsistent with normal browsing and match **sqlmap-driven SQLi scanning** accompanied by general reconnaissance using curl.

---

## 6) Conclusion
The investigated log segment (**Jun 25, 2025 10:45:00 — 11:34:57 (auto minute interval)**) shows coordinated probing behavior rooted in **sqlmap** (SQLi reconnaissance) and **curl** (scripted enumeration). Attackers targeted parameterized routes such as **`/search?q=`** and **`/products?id=`** and probed privileged surfaces (**`/admin`**, **`/login`**), generating **498 error responses** overall and **147 admin/auth requests** in this window. This activity warrants defensive controls including WAF signatures for sqlmap/curl patterns, strict input validation with parameterized DB queries, rate limiting, and improved access controls on admin/auth endpoints.

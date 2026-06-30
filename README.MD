# CodeIgniter 3 Production .htaccess

A production-ready Apache **.htaccess** configuration for **CodeIgniter 3**, designed to improve website performance, browser caching, security, SEO, and Google Lighthouse scores.

This configuration combines several Apache modules including **mod_rewrite**, **mod_expires**, **mod_headers**, and **mod_deflate** to provide an optimized production environment.

---

## Features

- Browser Cache Optimization
- Expires Header Configuration
- Cache-Control Header
- Gzip Compression
- HTTPS Enforcement
- WWW Canonical Redirect
- SEO Friendly URL Rewrite
- Security Hardening
- Directory Listing Protection
- Composer & Package Protection
- Hidden File Protection
- Static Asset Optimization
- Cross-Origin Resource Sharing (CORS)
- Google Lighthouse Friendly

---

# Architecture

```mermaid
flowchart TD

A[Client Request]

A --> B{HTTPS?}

B -- No --> C[Redirect to HTTPS + WWW]

B -- Yes --> D

C --> D

D{Static File Exists?}

D -- Yes --> E[Serve Static Asset]

D -- No --> F[index.php]

E --> G[Cache-Control Header]

G --> H[Expires Header]

H --> I[Gzip Compression]

F --> J[CodeIgniter Router]

J --> K[Application Controller]

K --> L[Response]

L --> I

I --> M[Browser]
```

---

# Configuration Overview

The configuration is divided into six major sections.

```text
.htaccess

├── Browser Cache
├── Expires Header
├── Cache-Control
├── Gzip Compression
├── Security
└── URL Rewrite
```

---

# 1. Disable Directory Listing

```apache
Options -Indexes
```

## Description

Disables Apache directory browsing.

Without this directive, users may be able to access the contents of folders that do not contain an `index.php` or `index.html` file.

### Example

```
uploads/
```

Without protection

```
photo.jpg
backup.sql
database.zip
```

With protection

```
403 Forbidden
```

### Benefits

- Prevents information disclosure
- Improves server security
- Hides directory structure

---

# 2. FileETag

```apache
FileETag MTime Size
```

## Description

Creates an ETag using:

- File Modification Time
- File Size

Browsers can validate cached files without downloading them again.

### Benefits

- Faster browser cache validation
- Lower bandwidth usage
- Better client-side caching

---

# 3. Expires Header

Apache Module

```
mod_expires
```

Defines browser cache expiration based on MIME type.

| Resource | Cache Duration |
|-----------|---------------|
| HTML | Immediately |
| JSON | 1 Day |
| CSS | 30 Days |
| JavaScript | 30 Days |
| Images | 1 Year |
| Fonts | 1 Year |

### Benefits

- Reduces HTTP requests
- Faster repeat visits
- Improves Google Lighthouse
- Reduces server load

---

# 4. Cache-Control Header

Apache Module

```
mod_headers
```

Adds explicit browser caching policies.

Example

CSS

```
Cache-Control:
public,max-age=2592000
```

Images

```
Cache-Control:
public,max-age=31536000
```

### Benefits

- Faster asset delivery
- Better browser cache utilization
- Lower network bandwidth

---

# 5. Cross-Origin Resource Sharing (CORS)

Allows browsers to load static assets from different origins.

```apache
Access-Control-Allow-Origin "*"
```

Supported assets

- CSS
- JavaScript
- Images
- Fonts
- SVG

### Benefits

- CDN compatibility
- Web font support
- Better asset sharing

---

# 6. Gzip Compression

Apache Module

```
mod_deflate
```

Compresses text-based resources before sending them to the browser.

Supported content types

- HTML
- CSS
- JavaScript
- JSON
- XML
- SVG

### Example

Original

```
500 KB
```

Compressed

```
120 KB
```

### Benefits

- Faster page loading
- Reduced bandwidth
- Better Core Web Vitals

---

# 7. Hidden File Protection

```apache
<FilesMatch "^\.">
Require all denied
</FilesMatch>
```

Protects hidden files including

```
.env
.git
.gitignore
.htaccess
```

### Benefits

- Prevents sensitive file exposure
- Improves application security

---

# 8. Composer Protection

Blocks public access to development files.

Protected files

```
composer.json
composer.lock
package.json
package-lock.json
yarn.lock
```

### Benefits

- Prevents dependency disclosure
- Reduces attack surface
- Hides framework information

---

# 9. CodeIgniter System Protection

```apache
RewriteRule ^system/ - [F,L]
```

Blocks direct access to the CodeIgniter system directory.

### Benefits

- Protects framework core files
- Prevents unauthorized access

---

# 10. HTTPS Enforcement

Automatically redirects all HTTP requests to HTTPS.

```
http://example.com
```

↓

```
https://www.example.com
```

### Benefits

- SSL enforcement
- Better security
- Improved SEO
- Secure cookies

---

# 11. WWW Canonical Redirect

Redirects all requests to the canonical **www** domain.

```
example.com
```

↓

```
www.example.com
```

### Benefits

- Prevents duplicate content
- Consistent URL structure
- Better SEO

---

# 12. Existing File Detection

Apache first checks whether the requested resource already exists.

If it exists

↓

Serve directly

Otherwise

↓

Forward request to CodeIgniter.

### Benefits

- Static files bypass PHP
- Faster response
- Lower CPU usage

---

# 13. URL Rewrite

```apache
RewriteRule ^(.*)$ index.php/$1 [L]
```

Transforms

```
/products
```

internally into

```
index.php/products
```

Users still see

```
/products
```

### Benefits

- Clean URLs
- SEO Friendly
- Better user experience

---

# Request Lifecycle

```mermaid
flowchart LR

A[Browser]

-->B[Apache]

-->C[Security Rules]

-->D[HTTPS Redirect]

-->E{Static File?}

E--Yes-->F[Cache-Control]

F-->G[Expires Header]

G-->H[Gzip]

H-->I[Response]

E--No-->J[CodeIgniter]

J-->K[Controller]

K-->L[Application]

L-->H
```

---

# Apache Modules Required

| Module | Required |
|---------|----------|
| mod_rewrite | ✅ |
| mod_headers | ✅ |
| mod_expires | ✅ |
| mod_deflate | ✅ |

Enable modules

Ubuntu

```bash
sudo a2enmod rewrite
sudo a2enmod headers
sudo a2enmod expires
sudo a2enmod deflate

sudo systemctl restart apache2
```

---

# Performance Benefits

| Optimization | Benefit |
|--------------|----------|
| Browser Cache | Faster repeat visits |
| Expires Header | Reduces HTTP requests |
| Cache-Control | Better browser caching |
| Gzip Compression | Smaller responses |
| Static Asset Bypass | Lower PHP processing |
| HTTPS Redirect | Better SEO |
| WWW Redirect | Canonical URLs |
| Hidden File Protection | Better security |
| Composer Protection | Hide dependency information |

---

# Lighthouse Impact

This configuration helps improve the following Lighthouse categories:

- Performance
- Best Practices
- SEO

Potential improvements include:

- Faster First Contentful Paint (FCP)
- Faster Largest Contentful Paint (LCP)
- Reduced Total Blocking Time (TBT)
- Better Cache Efficiency
- Reduced Network Transfer Size

> Actual Lighthouse scores depend on application code, images, server resources, and frontend optimization.

---

# Compatibility

- CodeIgniter 3
- Apache 2.4+
- PHP 7.x
- PHP 8.x
- Shared Hosting
- VPS
- Dedicated Server

---

# Recommended For

- Company Profile
- Government Applications
- ERP Systems
- POS Systems
- E-Commerce
- School Information Systems
- CMS
- Landing Pages
- High Traffic Websites

---

# Future Improvements

Possible enhancements include:

- HTTP/2 Push Optimization
- Brotli Compression
- Content Security Policy (CSP)
- Strict Transport Security (HSTS)
- Permissions Policy
- Referrer Policy
- X-Content-Type-Options
- X-Frame-Options
- X-XSS-Protection

---

# License

This project is released under the **MIT License**.

---

# Author

**Arif Efendi**

Backend Developer • Laravel Developer • CodeIgniter Developer

GitHub

```
https://github.com/yourusername
```
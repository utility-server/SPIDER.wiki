## Overview
This manual provides step-by-step instructions to configure Apache for bot and crawler detection, routing traffic to a specific service endpoint, and ensuring seamless integration with SPIDER. The configuration leverages `.htaccess` to identify and redirect traffic from search engine crawlers, social media bots, and performance monitoring services.

---

## Prerequisites
- Apache web server installed and running.
- Access to modify the `.htaccess` file or Apache virtual host configuration.
- SPIDER token (replace `YOUR_TOKEN` with the actual token).
- Basic understanding of Apache rewrite rules and mod_proxy.

---

### Click Here for .htaccess sample

## Configuration Steps

### 1. Enable Rewrite and Proxy Modules
Ensure the necessary Apache modules are enabled:
```bash
sudo a2enmod rewrite
sudo a2enmod proxy
sudo a2enmod proxy_http
sudo a2enmod headers
```
Restart Apache to apply changes:
```bash
sudo systemctl restart apache2
```

---

### 2. Create or Update `.htaccess`
Locate your site's root directory and create or modify the `.htaccess` file:
```bash
cd /path/to/your/site
nano .htaccess
```
Add the following configuration:
```apache
RewriteEngine On

# Redirect to canonical domain
RewriteCond %{HTTP_HOST} ^example\.com$ [NC]
RewriteRule ^(.*)$ http://example.com/$1 [L,R=301]

# Set environment variables for bot detection
SetEnvIfNoCase User-Agent ".*googlebot.*" spider_ua=1
SetEnvIfNoCase User-Agent ".*bingbot.*" spider_ua=1
SetEnvIfNoCase User-Agent ".*yandex.*" spider_ua=1
SetEnvIfNoCase User-Agent ".*baiduspider.*" spider_ua=1
SetEnvIfNoCase User-Agent ".*facebookexternalhit.*" spider_ua=1
SetEnvIfNoCase User-Agent ".*twitterbot.*" spider_ua=1
SetEnvIfNoCase User-Agent ".*applebot.*" spider_ua=1
SetEnvIfNoCase User-Agent ".*uptimerobot.*" spider_ua=1
SetEnvIfNoCase User-Agent ".*gtmetrix.*" spider_ua=1
SetEnvIfNoCase User-Agent ".*pingdom.*" spider_ua=1

# Redirect detected bots to ModuleSpider
RewriteCond %{ENV:spider_ua} 1
RewriteCond %{REQUEST_URI} !^/ModuleSpider [NC]
RewriteRule ^(.*)$ /ModuleSpider [L]

# Serve index.html by default for other requests
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^ index.html [L]

# Prevent non-bots from accessing /ModuleSpider
RewriteCond %{ENV:spider_ua} !1
RewriteRule ^ModuleSpider - [F]

# Proxy to SPIDER service endpoint
<IfModule mod_proxy.c>
    ProxyPass /ModuleSpider https://prod.service.utility-server.com
    ProxyPassReverse /ModuleSpider https://prod.service.utility-server.com
    RequestHeader set x-tts-cc-access-key "YOUR_TOKEN"
    RequestHeader set x-int-type "Apache"
</IfModule>

# Cache control headers
<FilesMatch ".*">
    Header set Cache-Control "private, max-age=600, must-revalidate"
</FilesMatch>
```

---

### 3. Replace Placeholder Values
- **example.com** – Replace with your actual domain.
- **YOUR_TOKEN** – Replace with your SPIDER access key.

---

### 4. Testing Configuration
1. Save and upload the `.htaccess` file.
2. Test by simulating bot user agents:
```bash
curl -A "googlebot" http://example.com
curl -A "bingbot" http://example.com
```
3. Confirm that bots are redirected to `/ModuleSpider`.

---

### 5. Debugging
- Check Apache logs for errors:
```bash
sudo tail -f /var/log/apache2/error.log
```
- Validate `.htaccess` syntax:
```bash
sudo apachectl configtest
```
- If errors are present, correct them and restart Apache:
```bash
sudo systemctl restart apache2
```

---

## Notes
- This configuration handles bot detection at the application level. Ensure no conflicting rewrite rules exist.
- Test on staging environments before deploying to production.

---

## Support
For assistance, contact SPIDER support or consult the Apache documentation for advanced rewrite and proxy configurations.


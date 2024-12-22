1. Open the NGINX Single Page Application code from our GitHub repository.
2. Create a backup of your NGINX config file.
3. Add the following `map` block under the `http{}` block in the config file:

```nginx
map $http_user_agent $SPIDER {
    default 0;
    ~*(googlebot|bingbot|yahoo! slurp|yandex|baiduspider|facebookexternalhit|twitterbot|rogerbot|linkedinbot|embedly|quora link preview|showyoubot|outbrain|pinterest|developers.google.com/+/web/snippet|slackbot|vkshare|w3c_validator|redditbot|applebot|whatsapp|flipboard|tumblr|bitlybot|skypeuripreview|nuzzel|discordbot|google page speed|vkshare|uptimerobot|statuscake|browserstack|dotcom-monitor|keycdn|site24x7|k6|calibreapp|paessler|telegrambot|petalbot|pagespeed insights|lighthouse|headlesschrome|web rendering service|google page speed insights|webpagetest|gtmetrix|pingdom|sitespeed.io|speedcurve) 1;
}
```

4. Insert the following code section into your `location / {}` block:

```nginx
if ($SPIDER = 1) {
    rewrite (.*) /ModuleSpider last;
}
```

5. Include the following `location /ModuleSpider {}` block within your server block:

```nginx
location /ModuleSpider {
    proxy_pass https://prod.service.utility-server.com;
    proxy_set_header x-tts-cc-access-key "YOUR_TOKEN";
    proxy_set_header x-int-type "NGINX";
}
```

6. Replace the placeholder `YOUR_TOKEN` with your SPIDER Secret token.
7. Perform an NGINX config test (`nginx -t`) and restart if successful.

---

### NGINX – PHP Application

1. Open the NGINX PHP application code from our GitHub repository.
2. Create a backup of your NGINX config file.
3. Add the same `map` block as shown above under the `http{}` block.
4. Insert the following code into your `location / {}` block:

```nginx
location / {
    if ($SPIDER = 1) {
        rewrite (.*) /ModuleSpider last;
    }
    rewrite (.*) /index.php$1 last;
}
```

5. Include the `location /ModuleSpider {}` block as shown above.
6. Replace the placeholder `YOUR_TOKEN` with your SPIDER Secret token.
7. Add the following if statement inside the PHP handler block (e.g., `location ~ [^/].php(/|$)`):

```nginx
if ($SPIDER = 1) {
    rewrite (.*) /ModuleSpider last;
}
```

8. Perform an NGINX config test (`nginx -t`) and restart if successful.

---

### NGINX – Reverse Proxy

1. Open the NGINX Reverse Proxy code from our GitHub repository.
2. Create a backup of your NGINX config file.
3. Add the same `map` block under the `http{}` block.
4. Insert the following code into your `location / {}` block:

```nginx
if ($SPIDER = 1) {
    rewrite (.*) /ModuleSpider last;
}
```

5. Include the `location /ModuleSpider {}` block within your server block.
6. Replace the placeholder `YOUR_TOKEN` with your SPIDER Secret token.
7. Perform an NGINX config test (`nginx -t`) and restart if successful.

---

## Nginx configurations:
- **Single Page Application:** [[nginx.conf](https://github.com/utility-server/SPIDER/blob/main/nginx.conf)](https://github.com/utility-server/SPIDER/blob/main/nginx.conf)
- **PHP application:** [[nginx-php/nginx.conf](https://github.com/utility-server/SPIDER/blob/main/nginx-php/nginx.conf)](https://github.com/utility-server/SPIDER/blob/main/nginx-php/nginx.conf)
- **Reverse Proxy:** [[nginx-reverse-proxy/nginx.conf](https://github.com/utility-server/SPIDER/blob/main/nginx-reverse-proxy/nginx.conf)](https://github.com/utility-server/SPIDER/blob/main/nginx-reverse-proxy/nginx.conf)
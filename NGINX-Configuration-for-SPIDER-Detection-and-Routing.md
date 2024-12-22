## Overview  
This guide outlines the steps to configure NGINX to detect bot and crawler traffic, routing it through SPIDER for dynamic rendering. By identifying user agents of known bots and redirecting them, SPIDER ensures optimized content delivery and SEO performance.  

## Prerequisites  
- NGINX installed and running.  
- Access to your NGINX configuration files.  
- SPIDER account credentials (Client ID, Secret Key, etc.).  
- Basic knowledge of NGINX configurations and server administration.  

---  

## NGINX – Single Page Application  

1. **Download Configuration:** Retrieve the NGINX SPA configuration from our [[GitHub repository](https://github.com/utility-server/SPIDER)](https://github.com/utility-server/SPIDER).  
2. **Backup Configuration:** Create a backup of your current NGINX configuration:  
   ```bash  
   cp /etc/nginx/nginx.conf /etc/nginx/nginx.conf.bak  
   ```  
3. **Add Bot Detection (map block):** Add the following under the `http{}` block:  
   ```nginx  
   map $http_user_agent $SPIDER {  
       default 0;  
       ~*(googlebot|bingbot|yahoo! slurp|yandex|baiduspider|facebookexternalhit|twitterbot|rogerbot|linkedinbot|embedly|quora link preview|showyoubot|outbrain|pinterest|developers.google.com/+/web/snippet|slackbot|vkshare|w3c_validator|redditbot|applebot|whatsapp|flipboard|tumblr|bitlybot|skypeuripreview|nuzzel|discordbot|google page speed|vkshare|uptimerobot|statuscake|browserstack|dotcom-monitor|keycdn|site24x7|k6|calibreapp|paessler|telegrambot|petalbot|pagespeed insights|lighthouse|headlesschrome|web rendering service|google page speed insights|webpagetest|gtmetrix|pingdom|sitespeed.io|speedcurve) 1;  
   }  
   ```  
4. **Modify Main Location Block:** Update the `location / {}` block:  
   ```nginx  
   if ($SPIDER = 1) {  
       rewrite (.*) /ModuleSpider last;  
   }  
   ```  
5. **Add SPIDER Routing:** Include this block within the server configuration:  
   ```nginx  
   location /ModuleSpider {  
       proxy_pass https://prod.service.utility-server.com;  
       proxy_set_header x-tts-cc-access-key "YOUR_TOKEN";  
       proxy_set_header x-int-type "NGINX";  
   }  
   ```  
6. **Replace Token:** Update `YOUR_TOKEN` with the secret key from your SPIDER account.  
7. **Validate and Restart:** Test and reload NGINX:  
   ```bash  
   nginx -t && systemctl reload nginx  
   ```  

---  

## NGINX – PHP Application  

1. **Download Configuration:** Access the PHP configuration from [[GitHub](https://github.com/utility-server/SPIDER)](https://github.com/utility-server/SPIDER).  
2. **Backup Configuration:**  
   ```bash  
   cp /etc/nginx/nginx.conf /etc/nginx/nginx.conf.bak  
   ```  
3. **Add Bot Detection:** Use the same `map` block as above under the `http{}` section.  
4. **Modify Main Location Block:**  
   ```nginx  
   location / {  
       if ($SPIDER = 1) {  
           rewrite (.*) /ModuleSpider last;  
       }  
       rewrite (.*) /index.php$1 last;  
   }  
   ```  
5. **Add SPIDER Routing:**  
   ```nginx  
   location /ModuleSpider {  
       proxy_pass https://prod.service.utility-server.com;  
       proxy_set_header x-tts-cc-access-key "YOUR_TOKEN";  
       proxy_set_header x-int-type "NGINX";  
   }  
   ```  
6. **Handle PHP Traffic:** Insert this inside the PHP location block:  
   ```nginx  
   if ($SPIDER = 1) {  
       rewrite (.*) /ModuleSpider last;  
   }  
   ```  
7. **Validate and Restart:**  
   ```bash  
   nginx -t && systemctl reload nginx  
   ```  

---  

## NGINX – Reverse Proxy  

1. **Download Configuration:** Access the reverse proxy configuration from [[GitHub](https://github.com/utility-server/SPIDER)](https://github.com/utility-server/SPIDER).  
2. **Backup Configuration:**  
   ```bash  
   cp /etc/nginx/nginx.conf /etc/nginx/nginx.conf.bak  
   ```  
3. **Add Bot Detection:** Use the same `map` block under the `http{}` block.  
4. **Modify Main Location Block:**  
   ```nginx  
   if ($SPIDER = 1) {  
       rewrite (.*) /ModuleSpider last;  
   }  
   ```  
5. **Add SPIDER Routing:**  
   ```nginx  
   location /ModuleSpider {  
       proxy_pass https://prod.service.utility-server.com;  
       proxy_set_header x-tts-cc-access-key "YOUR_TOKEN";  
       proxy_set_header x-int-type "NGINX";  
   }  
   ```  
6. **Replace Token:** Update `YOUR_TOKEN` with your SPIDER secret.  
7. **Validate and Restart:**  
   ```bash  
   nginx -t && systemctl reload nginx  
   ```  

---  

## Configuration Files  
- **SPA Config:** [[nginx.conf](https://github.com/utility-server/SPIDER/blob/main/nginx.conf)](https://github.com/utility-server/SPIDER/blob/main/nginx.conf)  
- **PHP Config:** [[nginx-php/nginx.conf](https://github.com/utility-server/SPIDER/blob/main/nginx-php/nginx.conf)](https://github.com/utility-server/SPIDER/blob/main/nginx-php/nginx.conf)  
- **Reverse Proxy Config:** [[nginx-reverse-proxy/nginx.conf](https://github.com/utility-server/SPIDER/blob/main/nginx-reverse-proxy/nginx.conf)](https://github.com/utility-server/SPIDER/blob/main/nginx-reverse-proxy/nginx.conf)
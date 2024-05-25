# Onboarding SPIDER

Onboarding SPIDER is straightforward. Just email the authorized agency with the following information, along with any additional details about your pain points and expectations:

1. **Your Domain:** (e.g., www.mybusinessdomain.com)
2. **Required Renders (render quota per month):** Estimate the hits received from bots and crawlers using server logs.
3. **Cache Days:** Specify the duration for caching to conserve rendering credits. SPIDER maintains cache after the first request to handle subsequent requests from bots and crawlers.

Upon receiving your request, we will send a payment link based on your requirements.

After payment, we will provide the following details to kickstart your SPIDER experience:

1. **Client ID:** A unique identifier for your account.
2. **Backend:** An endpoint where SPIDER will retrieve data.
3. **Endpoint:** An endpoint where SPIDER is accessible to receive bot and crawler traffic.
4. **Access Key:** Authentication key to access the SPIDER module.
5. **Secret Key:** Authentication key for the client to connect to SPIDER.

Congratulations! With these details, you're all set to unlock the magic of SPIDER.

# Configuring Routing for SPIDER

Configuring SPIDER is easy and requires basic technical skills. If you need assistance, please reach out to us. We're happy to configure SPIDER for you at no extra cost.

To identify bot and crawler traffic and direct it to SPIDER, follow the steps below based on your specific setup and use-case.

## NGINX – Single Page Application:

1. Open the NGINX Single Page Application code from our GitHub repository.
2. Create a backup of your NGINX config file.
3. Add the `map{...}` sections from GitHub under the `http{...}` blocks in the config file.
4. Insert the following code section into your `location / {..}` block:

```nginx
if ($SPIDER = 1) {
    rewrite (.*) /ModuleSpider last;
}
```

* Include the `location /ModuleSpider {...}` block within your server block under the `location / {..}` block.
* Replace the placeholder `YOUR_TOKEN` with your SPIDER Secret token.
* Perform an NGINX config test and restart if successful.

### NGINX – PHP Application:

1. Open the NGINX PHP application code from our GitHub repository.
2. Create a backup of your NGINX config file.
3. Add the `map{...}` sections from GitHub before the server block in the config file.
4. Insert the following code section into your `location / {..}` block:

```nginx
location / {
    if ($SPIDER = 1) {
        rewrite (.*) /ModuleSpider last;
    }
    rewrite (.*) /index.php$1 last;
}
```

* Include the `location /ModuleSpider {...}` block within your server block under the `location / {..}` block.
* Replace the placeholder `YOUR_TOKEN` with your SPIDER Secret token.
* Add the following if statement in your `~ [^/].php(/|$)` location block:

```nginx
if ($SPIDER = 1) {
    rewrite (.*) /ModuleSpider last;
}
```

* Perform an NGINX config test and restart if successful.

### NGINX – Reverse Proxy:

1. Open the NGINX Reverse Proxy code from our GitHub repository.
2. Create a backup of your NGINX config file.
3. Add the `map{...}` sections from GitHub under the `http{...}` blocks in the config file.
4. Insert the following code section into your `location / {..}` block:

```nginx
if ($SPIDER = 1) {
    rewrite (.*) /ModuleSpider last;
}
```

* Include the `location /ModuleSpider {...}` block within your server block under the `location / {..}` block.
* Replace the placeholder `YOUR_TOKEN` with your SPIDER Secret token.
* Perform an NGINX config test and restart if successful.

## Nginx configurations:
* Single Page Application: [nginx.conf](https://github.com/utility-server/SPIDER/blob/main/nginx.conf)
* PHP application: [nginx-php/nginx.conf](https://github.com/utility-server/SPIDER/blob/main/nginx-php/nginx.conf)
* reverse proxy: [nginx-reverse-proxy/nginx.conf](https://github.com/utility-server/SPIDER/blob/main/nginx-reverse-proxy/nginx.conf)
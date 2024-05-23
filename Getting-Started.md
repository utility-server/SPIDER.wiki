# Getting Started with SPIDER:

Onboarding SPIDER is a breeze.

Simply drop an email to authorized agency containing the following information, along with any additional details about pain points and expectations:

1. **Your Domain:** www.mybusinessdomain.com
2. **Required Renders (render quota per month):** Estimate the hits received from bots and crawlers using server logs.
3. **Cache Days:** Specify the duration for caching to safeguard rendering credits. SPIDER maintains cache after the first request to cater to subsequent requests from bots and crawlers.

Once we receive your request, we will send a payment link based on your requirements.

Upon payment, we will share the following details to kickstart your SPIDER experience:

1. **Client ID:** A unique identifier for your account.
2. **Backend:** An endpoint where SPIDER will retrieve data.
3. **Endpoint:** An endpoint where SPIDER is accessible to receive bot and crawler traffic.
4. **Access Key:** Authentication key to access SPIDER module
5. **Secret Key:** Authentication key for the client to connect to SPIDER.

Congratulations! With these details, you're all set to unlock the magic of SPIDER.

# Configuring Routing for SPIDER: 

Configuring SPIDER is a straightforward process that requires basic technical skills. If you need assistance, please don't hesitate to reach out to us. We're more than happy to configure SPIDER for you at no extra cost.

To identify bot and crawler traffic and direct it to SPIDER, follow the steps below based on your specific setup and use-case.

## NGINX – Single Page Application:

1. Open the Nginx Single Page Application code from our GitHub repository.
2. It's recommended to create a backup of your Nginx config file.
3. Add the map{...} sections from GitHub under the http{...} blocks in the config file.
4. Insert the following code section into your location / {..} block:

<blockquote>if ($SPIDER = 1) {

    rewrite (.*) /SPIDERpage last;

}
</blockquote>
* Include the location /SPIDERpage {...} block within your server block under the location / {..} block.
* Replace the placeholder YOUR_TOKEN with your SPIDER Secret token.
* Perform an Nginx config test and restart if successful.

### NGINX – PHP Application:

1. Open the Nginx PHP application code from our GitHub repository.
2. It's recommended to create a backup of your Nginx config file.
3. Add the map{...} sections from GitHub before the server block in the config file.
4. Insert the following code section into your location / {..} block:

<blockquote>location / {

    if ($SPIDER = 1) {

        rewrite (.*) /SPIDERpage last;

    }

    rewrite (.*) /index.php$1 last;

}
</blockquote>
* Include the location /SPIDERpage {...} block within your server block under the location / {..} block.
* Replace the placeholder YOUR_TOKEN with your SPIDER Secret token.
* Add the following if statement in your ~ [^/].php(/|$) location block:

<blockquote>if ($SPIDER = 1) {

    rewrite (.*) /SPIDERpage last;

}
</blockquote>
* Perform an Nginx config test and restart if successful.

### NGINX – Reverse Proxy:

1. Open the Nginx Reverse Proxy code from our GitHub repository.
2. It's recommended to create a backup of your Nginx config file.
3. Add the map{...} sections from GitHub under the http{...} blocks in the config file.
4. Insert the following code section into your location / {..} block:

<blockquote>if ($SPIDER = 1) {

    rewrite (.*) /SPIDERpage last;

}
</blockquote>
* Include the location /SPIDERpage {...} block within your server block under the location / {..} block.
* Replace the placeholder YOUR_TOKEN with your SPIDER Secret token.
* Perform an Nginx config test and restart if successful.

<blockquote>Now that you've had the opportunity to delve into this document, you're likely feeling excited about the potential SPIDER holds for your website. SPIDER stands as a transformative solution, ensuring that your JavaScript-driven website communicates seamlessly with search engine bots, optimizing visibility and indexing. Should you encounter any queries or require assistance, remember that the SPIDER team is readily available to support you. In essence, SPIDER bridges the gap between JavaScript complexity and search engine comprehension, empowering your online presence and SEO performance. It's the key to unlocking your website's full potential in the digital realm.
</blockquote>
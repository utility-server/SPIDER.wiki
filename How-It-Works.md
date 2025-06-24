Many users wonder about the inner workings of SPIDER and how it enhances website visibility. Let's delve into its mechanics:

When a search engine like Googlebot visits your website, it initiates the crawling process, examining your site's content.

This routine navigation uncovers a common challenge: as users hover over menu items, a detailed list of links appears, facilitating easy navigation for search engines:

![How SPIDER works](https://utility-server-public.s3.ap-south-1.amazonaws.com/howitworks-1.png)

However, a crucial revelation occurs when we simulate Googlebot's visit: these vital links vanish into thin air:

![How SPIDER works](https://utility-server-public.s3.ap-south-1.amazonaws.com/howitworks-2.png)

This discrepancy becomes a significant hindrance for websites aiming to optimize their ranking for inner pages listed in these menus.

In essence, this complication creates unnecessary barriers, potentially impeding search engines from effectively crawling and indexing these essential inner pages.

Without proper indexing, achieving desirable rankings for these inner pages becomes an uphill battle. SPIDER steps in to bridge this gap, ensuring that every aspect of your website is comprehensively indexed, ultimately enhancing your SEO performance and online visibility.

![SPIDER - Flow diagram](https://utility-server-public.s3.ap-south-1.amazonaws.com/spider-how-it-works.drawio.png?v=1)

### Understanding 504 Gateway Timeout in SPIDER

#### ✅ When is a 504 OK?

SPIDER is primarily designed for bots and crawlers. Its goal is to ensure these automated agents receive fully rendered, content-rich pages. So why do you sometimes see a `504 Gateway Timeout`? And why is it acceptable in certain cases?

#### 🍳 How SPIDER Works (and Why Timeouts Can Happen)

SPIDER functions as a **pre-rendering engine**. It loads the requested page, executes all JavaScript, waits for all background/API calls to complete, and only then saves the fully-rendered result for future use (caching). Think of it like preparing a recipe — SPIDER waits until everything is "cooked" before serving the final dish.

The **first request** for a page that isn’t yet cached may take longer than most web servers or gateways are configured to wait. Since SPIDER is working in-depth — rendering the full page, resolving assets, and making multiple API calls — this initial load might exceed typical timeout thresholds, resulting in a 504.

However, this is **by design**:

* SPIDER may continue rendering the page in the background.
* The request might be proxied with partial data if available.
* Crawlers may receive a 504 and requested to revisit shortly after, at which point the content will be cached and served quickly.

#### 🚀 Pro Tip: Use the Cache Warmup Tool

To avoid 504s for high-priority pages:

* Use SPIDER’s **CacheWarmup utility** with your sitemap.
* This tool preloads and caches important pages in advance based on your TTL (Time to Live) settings.
* When TTL expires, SPIDER will automatically rebuild the cache using background jobs — ensuring fresh content is always available for your users and crawlers.

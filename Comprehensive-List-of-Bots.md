### **1. Search Engine Bots**
These bots are primarily used by search engines for indexing and ranking websites:

| **Bot Name**       | **Regex**                  | **Official URL**                                   |
|--------------------|---------------------------|--------------------------------------------------|
| Googlebot          | `~*googlebot`             | [Googlebot](https://developers.google.com/search/docs/basics/googlebot) |
| Yahoo! Slurp       | `~*yahoo!\ slurp`         | [Yahoo! Slurp](https://help.yahoo.com/)          |
| Bingbot            | `~*bingbot`               | [Bingbot](https://www.bing.com/webmasters/help/which-crawlers-does-bing-use-8c184ec0) |
| Yandex             | `~*yandex`                | [Yandex](https://yandex.com/support/webmaster/robot-working.html) |
| Baiduspider        | `~*baiduspider`           | [Baiduspider](https://www.baidu.com/search/spider.html) |

---

### **2. Social Media Bots**
These bots fetch metadata (e.g., Open Graph tags) for previews when sharing links on social platforms:

| **Bot Name**          | **Regex**                  | **Official URL**                                   |
|-----------------------|---------------------------|--------------------------------------------------|
| Facebookexternalhit   | `~*facebookexternalhit`   | [Facebook External Hit](https://developers.facebook.com/docs/sharing/webmasters/crawler) |
| Twitterbot            | `~*twitterbot`            | [Twitterbot](https://developer.twitter.com/en/docs/twitter-for-websites/cards/guides/getting-started) |
| LinkedInBot           | `~*linkedinbot`           | [LinkedIn Bot](https://www.linkedin.com/help/linkedin/answer/46687/making-your-website-shareable-on-linkedin) |
| Slackbot              | `~*slackbot`              | [Slackbot](https://api.slack.com/robots)          |
| VKShare               | `~*vkshare`               | [VKShare](https://vk.com/dev/)                   |
| Tumblr                | `~*tumblr`                | [Tumblr Bot](https://www.tumblr.com/docs/en/api/v2) |
| SkypeUriPreview       | `~*skypeuripreview`       | [Skype URI Preview](https://support.skype.com/)  |
| DiscordBot            | `~*discordbot`            | [Discord Bot](https://discord.com/developers/docs/topics/oauth2) |
| TelegramBot           | `~*telegrambot`           | [Telegram Bot](https://core.telegram.org/bots)   |
| WhatsApp              | `~*whatsapp`              | [WhatsApp Crawler](https://www.whatsapp.com/)    |

---

### **3. Monitoring and Performance Testing Bots**
These bots are used by website performance testing and uptime monitoring tools:

| **Bot Name**          | **Regex**                      | **Official URL**                                   |
|-----------------------|-------------------------------|--------------------------------------------------|
| Google Page Speed     | `~*google\ page\ speed`       | [Google PageSpeed](https://pagespeed.web.dev/)   |
| Pagespeed Insights    | `~*pagespeed\ insights`       | [PageSpeed Insights](https://developers.google.com/speed/pagespeed/insights/) |
| Lighthouse            | `~*lighthouse`                | [Lighthouse](https://developers.google.com/web/tools/lighthouse) |
| HeadlessChrome        | `~*headlesschrome`            | [Headless Chrome](https://developer.chrome.com/docs/extensions/mv3/headless/) |
| Web Rendering Service | `~*web\ rendering\ service`   | [Web Rendering Service](https://developers.google.com/search/docs/crawling-indexing/rendering) |
| WebPageTest           | `~*webpagetest`               | [WebPageTest](https://www.webpagetest.org/)      |
| GTmetrix              | `~*gtmetrix`                  | [GTmetrix](https://gtmetrix.com/)                |
| Pingdom               | `~*pingdom`                   | [Pingdom](https://www.pingdom.com/)              |
| Sitespeed.io          | `~*sitespeed.io`              | [Sitespeed.io](https://www.sitespeed.io/)        |
| SpeedCurve            | `~*speedcurve`                | [SpeedCurve](https://speedcurve.com/)            |
| BrowserStack          | `~*browserstack`              | [BrowserStack](https://www.browserstack.com/)    |
| Dotcom-Monitor        | `~*dotcom-monitor`            | [Dotcom-Monitor](https://www.dotcom-monitor.com/) |
| KeyCDN                | `~*keycdn`                    | [KeyCDN](https://www.keycdn.com/)                |
| Site24x7              | `~*site24x7`                  | [Site24x7](https://www.site24x7.com/)            |
| Calibre               | `~*calibreapp`                | [Calibre](https://calibreapp.com/)               |
| K6                    | `~*k6`                        | [K6](https://k6.io/)                             |
| Paessler (PRTG)       | `~*paessler`                  | [PRTG Network Monitor](https://www.paessler.com/) |

---

### **4. Content Validation and Preview Bots**
These bots validate website content, preview links, or ensure quality:

| **Bot Name**          | **Regex**                      | **Official URL**                                   |
|-----------------------|-------------------------------|--------------------------------------------------|
| Embedly               | `~*embedly`                   | [Embedly](https://embed.ly/)                     |
| Quora Link Preview    | `~*quora\ link\ preview`      | [Quora Preview](https://www.quora.com/)          |
| W3C Validator         | `~*w3c_validator`             | [W3C Validator](https://validator.w3.org/)       |
| RedditBot             | `~*redditbot`                 | [Reddit Bot](https://www.reddit.com/)            |
| AppleBot              | `~*applebot`                  | [AppleBot](https://support.apple.com/)           |
| Flipboard             | `~*flipboard`                 | [Flipboard](https://flipboard.com/)              |
| BitlyBot              | `~*bitlybot`                  | [Bitly Bot](https://bitly.com/)                  |
| Nuzzel                | `~*nuzzel`                    | [Nuzzel](https://www.nuzzel.com/)                |
| Outbrain              | `~*outbrain`                  | [Outbrain](https://www.outbrain.com/)            |
| Pinterest/0.          | `~*pinterest\/0\.`            | [Pinterest](https://www.pinterest.com/)          |
| PinterestBot          | `~*pinterestbot`              | [PinterestBot](https://help.pinterest.com/)      |
| Bitrix Link Preview   | `~*bitrix\ link\ preview`     | [Bitrix](https://www.bitrix24.com/)              |
| Xing ContentTabReceiver | `~*xing-contenttabreceiver`  | [Xing](https://www.xing.com/)                    |
| Google Inspection Tool | `~*google-inspectiontool`    | [Google Inspection Tool](https://search.google.com/search-console/) |
| PetalBot              | `~*petalbot`                  | [PetalBot](https://petalsearch.com/)             |

---

### Notes:
- **Regex Patterns**: These patterns are used to identify each bot via their User-Agent string.
- **Official URLs**: Refer to the provided links for more details about each bot.
- **Purpose**: This list can be used for monitoring, analytics, or blocking specific bots.


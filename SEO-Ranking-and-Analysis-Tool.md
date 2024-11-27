**Overview:**

This tool is designed to evaluate the SEO performance of an HTML document by checking a wide range of on-page SEO factors. It provides a detailed score and an analysis report based on 22 critical SEO components.

---

### Key Features:
The tool checks the following 22 SEO elements:
1. **Title Tag**
2. **Meta Description**
3. **Headings Count (H1, H2, H3)**
4. **Internal Links**
5. **External Links**
6. **Open Graph Tags**
7. **Twitter Cards**
8. **Structured Data**
9. **Sitemap**
10. **Robots.txt**
11. **Embedded Stylesheets**
12. **Embedded Scripts**
13. **Canonical Link**
14. **Keyword Density**
15. **Content Length**
16. **DOM Depth**
17. **Image ALT Text**
18. **Favicon**
19. **Viewport Meta Tag**
20. **Language Attribute**
21. **HTTPS Protocol in Links**
22. **Broken Links**

Each component is analyzed and a score is assigned based on its SEO impact.

---

### Usage Instructions

**1. Input HTML Content**

The tool requires HTML content to be provided as an input. You can either provide the raw HTML or a URL pointing to an HTML page.

- **Raw HTML**: Provide the entire HTML code of the page.
- **URL**: Provide the URL of the page you want to analyze (Note: The function currently works with the raw HTML provided).

**2. Analyze HTML Document**

Once the HTML is provided, run the tool to analyze the document. The tool will evaluate the HTML structure, checking the 22 SEO components.

**3. Output: SEO Score & Analysis**

After the analysis, the tool will output:
- **SEO Score**: A numerical value that represents the overall SEO strength of the page.
- **Detailed Analysis Report**: A list of all 22 SEO components, their current status (Present/Absent), their impact on SEO, and whether they positively or negatively affect the overall score.

Each component will include:
- **Component**: The name of the SEO element.
- **Count**: The number of times the element is found.
- **Status**: Whether the element is present or missing.
- **Impact**: Whether the presence of the element is positively or negatively impacting SEO.
- **Reason**: An explanation of why the element is important for SEO.
- **Points**: The points awarded or deducted based on the element's presence and quality.

---

### Detailed Component Breakdown

**1. Title Tag**
- **Importance**: The title tag is crucial for SEO as it describes the content of the page. The tool checks if the title is within the optimal length range (10-70 characters).
- **Points**: +10 points if the title is between 10-70 characters, otherwise 0 points.

**2. Meta Description**
- **Importance**: The meta description summarizes the page content. It is shown in search engine results and should be 50-160 characters.
- **Points**: +10 points if the description is within 50-160 characters.

**3. Headings (H1, H2, H3)**
- **Importance**: Headings provide structure to the content. The tool checks the number of headings and ensures proper use of H1, H2, and H3 tags.
- **Points**: +10 points for having H1, H2, and H3 tags. Missing headings will reduce the score.

**4. Internal Links**
- **Importance**: Internal links connect the page to other parts of the website, improving navigation and SEO.
- **Points**: +10 points for having more than 3 internal links.

**5. External Links**
- **Importance**: External links to authoritative websites improve credibility. 
- **Points**: +10 points for having more than 1 external link.

**6. Open Graph Tags**
- **Importance**: Open Graph tags are used to optimize the page for social media sharing.
- **Points**: +10 points if Open Graph tags are present.

**7. Twitter Cards**
- **Importance**: Twitter Cards allow the page to be displayed more effectively when shared on Twitter.
- **Points**: +10 points if Twitter Cards are present.

**8. Structured Data (JSON-LD)**
- **Importance**: Structured data helps search engines understand page content and improves search visibility.
- **Points**: +10 points if structured data (JSON-LD) is present.

**9. Sitemap**
- **Importance**: A sitemap helps search engines crawl the website more efficiently.
- **Points**: +10 points if a sitemap link is present.

**10. Robots.txt**
- **Importance**: A robots.txt file helps search engines understand which pages to crawl.
- **Points**: +10 points if robots.txt is present.

**11. Embedded Stylesheets**
- **Importance**: The presence of embedded stylesheets affects page load speed and optimization.
- **Points**: +5 points if embedded stylesheets are found.

**12. Embedded Scripts**
- **Importance**: Embedded scripts (JavaScript) can slow down the page load time.
- **Points**: +5 points if embedded scripts are found.

**13. Canonical Link**
- **Importance**: A canonical link helps prevent duplicate content issues.
- **Points**: +10 points if a canonical link is present.

**14. Keyword Density**
- **Importance**: Proper keyword density ensures SEO relevance without keyword stuffing.
- **Points**: +10 points if keyword density is between 1-3%. Points will be deducted if it’s outside the optimal range.

**15. Content Length**
- **Importance**: Longer, high-quality content tends to rank better.
- **Points**: +10 points for content with more than 300 words.

**16. DOM Depth**
- **Importance**: A shallow DOM structure improves page load speed.
- **Points**: +10 points for DOM depth under 1000 elements.

**17. Image ALT Text**
- **Importance**: ALT text helps search engines understand image content and improves accessibility.
- **Points**: +10 points if more than 80% of images have ALT attributes.

**18. Favicon**
- **Importance**: A favicon improves user experience and branding.
- **Points**: +5 points if a favicon is present.

**19. Viewport Meta Tag**
- **Importance**: The viewport meta tag is necessary for mobile responsiveness.
- **Points**: +10 points if the viewport meta tag is present.

**20. Language Attribute**
- **Importance**: The language attribute helps search engines deliver content to the right audience.
- **Points**: +5 points if the language attribute is set.

**21. HTTPS Protocol in Links**
- **Importance**: HTTPS ensures that the page is secure and trusted.
- **Points**: +5 points if HTTPS links are used.

**22. Broken Links**
- **Importance**: Broken links can harm user experience and SEO.
- **Points**: +10 points if no broken links are found. Points are deducted if broken links are present.

---

### Interpretation of Results

- **Score Range**: The tool will output a score based on the points for each component.
  - A score of **180+** is excellent SEO.
  - A score of **120-180** is good, with room for improvement.
  - A score below **120** indicates significant SEO issues that need to be addressed.

- **Analysis**: For each component, you will see:
  - **Status**: Whether the component is present or absent.
  - **Impact**: Whether its presence or absence has a positive or negative impact on SEO.
  - **Reason**: Why each element matters for SEO.
  - **Points**: The points awarded based on the SEO best practices for each element.

---

### Best Practices

- Ensure that **Title Tag** and **Meta Description** are concise and well-optimized for search engines.
- Use **headings** (H1, H2, H3) to structure content and improve readability.
- Add **internal** and **external links** for better site navigation and authority.
- Implement **Open Graph Tags** and **Twitter Cards** for better social media sharing.
- Ensure **structured data** is implemented for better search engine understanding.
- Keep content length above 300 words and ensure **image ALT texts** are descriptive.
- Avoid **broken links** and ensure the site is secure with **HTTPS**.

---

### Conclusion

This tool provides comprehensive analysis and feedback on SEO elements. It helps identify areas of improvement and optimize your web page for better search engine rankings and user experience.
# Groful Game Studios

The official website for **Groful Game Studios** (`groful.github.io`), complete with browser game showcases, How-to-Play guides, full SEO configuration, Google AdSense integration, and required legal pages.

## Included Files
- `index.html` — Main studio website with SEO meta tags, JSON-LD structured data, Google AdSense tags, About Us section, playable game cards with **How to Play** guides, Contact Us form, and footer links.
- `privacy.html` — Google AdSense-compliant Privacy Policy (covering cookies, analytics, DoubleClick DART cookies, COPPA, GDPR/CCPA).
- `terms.html` — Terms and Conditions covering acceptable use, intellectual property rights, and liability disclaimers.
- `robots.txt` — Search engine crawler rules pointing to `sitemap.xml`.
- `sitemap.xml` — XML sitemap listing all public pages for Google Search Console indexing.
- `ads.txt` — Google AdSense authorized digital sellers file (`google.com, pub-5639644184822168, DIRECT, f08c47fec0942fa0`).
- `LICENSE` — All Rights Reserved copyright notice for GitHub.
- `README.md` — Setup, SEO, and publishing notes.

## Publish on GitHub Pages
1. Upload all 8 files (`index.html`, `privacy.html`, `terms.html`, `robots.txt`, `sitemap.xml`, `ads.txt`, `LICENSE`, and `README.md`) to the root of your `groful.github.io` repository.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Choose your `main` branch and `/ (root)`, then click **Save**.
5. Once live, verify:
   - `https://groful.github.io/`
   - `https://groful.github.io/robots.txt`
   - `https://groful.github.io/sitemap.xml`
   - `https://groful.github.io/ads.txt`
   - `https://groful.github.io/privacy.html`
   - `https://groful.github.io/terms.html`

## Google Search Console Indexing
1. Open [Google Search Console](https://search.google.com/search-console) and add `https://groful.github.io/` under **URL prefix**.
2. Verify ownership using **Google Analytics** / **Google Tag Manager** (already installed in `<head>`) or the HTML tag method.
3. Open **Sitemaps** in the left menu, enter `sitemap.xml`, and click **Submit**.
4. Use **URL Inspection** on `https://groful.github.io/` and click **Request Indexing**.

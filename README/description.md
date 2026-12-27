---
tagline: The files bots ask a Hugo site for
---
A Hugo module that writes what crawlers and other bots look for on a site:

- `ads.txt`, the ad networks that may sell the site's advertising space
- `ai.txt`, what may be used to train AI models
- `.well-known/assetlinks.json`, which lets the site handle its own addresses
- `sitemap.xml`, with each page's translations
- a page that says the site is not a WordPress site, which addresses that bots try on WordPress, such as `/wp-login.php`, redirect to

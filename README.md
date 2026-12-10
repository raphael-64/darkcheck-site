# darkcheck-site

What is served at [darkcheck.dev](https://darkcheck.dev): the landing page and `feed.json`.

`feed.json` is the public feed the `darkcheck accounts` command downloads and matches locally. It holds metadata only: which organisations appear in known data breaches or were named on ransomware leak sites, and when. It contains no leaked records and no links to leak sites.

Data: [Have I Been Pwned](https://haveibeenpwned.com) breach list and [RansomLook](https://www.ransomlook.io) leak-site listings, both CC BY 4.0.

`feed.json` is rebuilt automatically. Do not edit it by hand.

# Next steps — where we left off (5 December 2026)

Start here next session. The full history is in [README.md](README.md).

## Done on 5 Dec 2026 (live)

- Google Maps, "Read reviews" and "Google listing" links, plus `hasMap`, now open the Business Profile directly (`https://maps.google.com/?cid=4611536118844118917`) instead of a Maps search.
- The 12 homepage FAQ questions are now `<h3>` headings and still match the `FAQPage` JSON-LD.
- An outside SEO audit was checked against the code. Structured data, the Visit map, menu prices as text and the subway mention were all already there. Don't add "Greektown": it's further west (Chester/Pape), and the cafe is east of Main Street.

## Search Console snapshot (28 days, 6 Nov – 3 Dec 2026)

29 clicks, 1.83K impressions, average position 12.3.

| Query | Impressions | Position |
|---|---|---|
| breakfast near me | 100 | 11.2 |
| cafe near me | 82 | 9.8 |
| food near me | 82 | 16.5 |
| rehoboth cafe | 57 | 4.9 |
| brunch near me | 22 | 6.9 |
| brunch danforth | 15 | 17.3 |
| cafe danforth | 15 | 44.6 |
| breakfast danforth | 14 | 16.3 |
| ethiopian restaurant danforth | 13 | 18.9 |
| ethiopian restaurant toronto | 10 | 19.5 |
| cafes on the danforth | 9 | 19.6 |

## To do

### 1. Late December 2026: re-check, then change titles
Titles are frozen until the 24 Nov update has been measured. Re-check the 28-day report in late December and compare it with the snapshot above. Then:
- **Homepage title:** `Rehoboth Cafe | Ethiopian Restaurant & Brunch on the Danforth, Toronto`. "Ethiopian restaurant danforth/toronto" ranks around 19, and the current title doesn't say "restaurant".
- **Visit title:** `Hours & Directions | Rehoboth Cafe, 2737 Danforth Ave, Toronto` (it has no location now).
- Update the matching `og:title` and the `sitemap.xml` lastmod.

### 2. Bing Webmaster Tools (you, ~5 min)
Import rehobothcafe.com from Google Search Console at <https://www.bing.com/webmasters>. This also covers AI tools that use Bing's results.

### 3. Google Business Profile (the owner; we don't edit it)
- Add the categories "Ethiopian restaurant", "Breakfast restaurant" and "Brunch restaurant".
- Ask happy customers for reviews (46 is low for the Danforth). A QR code on the tables or receipts helps.
- Post photos and updates regularly.

### 4. About and Visit pages (needs owner details)
Ask the owner for:
- their story
- the walking time from Main Street Station (the FAQ has an `EDIT` note waiting for it)
- which payment methods they take
- catering or group bookings
Then add real text to `about.html` and `visit.html`. Don't invent details.

### 5. Older owner confirmations
See "Still to do" in [README.md](README.md#still-to-do): prices and tax, Tibs Firfir meat, the direct order link and real photos.

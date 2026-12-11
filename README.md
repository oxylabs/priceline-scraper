# Priceline Scraper API

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=priceline-scraper&utm_campaign=banner&groupid=877)

<p align="left">
  <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=priceline-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%9A%80_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
  <a href="https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=priceline-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%9A_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
  <a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=priceline-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%8A_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
  <a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
  <a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
</p>

Oxylabs’ [Priceline Scraper](https://oxylabs.io/products/web-api/scrape/targets/priceline?utm_source=github&utm_medium=referral&utm_content=priceline-scraper&groupid=877) is a dedicated endpoint for collecting public Priceline data, so you do not have to build and maintain the fetching layer yourself. New projects reach it through [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=priceline-scraper&groupid=877); this guide explains how the Priceline Scraper works and provides code examples you can run.

- [What is the Priceline Scraper?](#what-is-the-priceline-scraper)
- [How it works](#how-it-works)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## What is the Priceline Scraper?

Priceline is an online travel agency selling hotels, flights, cars and packages, and it is best
known for opaque inventory — Express Deals, where the property is only named after booking. That
makes it a useful source for two different things: the published rate for a named hotel, and the
discounted rate for an unnamed one in the same area.

The practical constraint is the same as on any OTA. Prices depend on dates, party size, currency
and point of sale, so a request without those is not reproducible, and the results are assembled
client-side. Opaque listings are deliberately incomplete: you get a star rating, an area and a
price, not an identity, so treat them as a separate dataset rather than trying to join them to
named properties.

> **About this guide:** Web Scraper API is currently available to existing customers only — the documentation now lists it as *Web Scraper API (Classic)*. It is kept for customers who already use Web Scraper API. If you are new to Oxylabs, use [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=priceline-scraper&groupid=877) and the [Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=priceline-scraper&groupid=877) instead.

## How it works

You can get Priceline results by providing your own URLs to our service. We can return the HTML for any Priceline page you like.

### Python code example

The example below illustrates how you can get HTML of Priceline page.

```python
import requests
from pprint import pprint

# Structure payload.
payload = {
    'source': 'universal',
    'url': 'https://www.priceline.com/hotels?semprod=brand&refid=plgooglecpcbsl&refclickid=d%3ac%7c10941049094%7c460243569023%7cpriceline%7ce%7cg%7ckwd-10842441%7c9062284&gad_source=1&gclid=cj0kcqiayewrbhddarisagp1mwt8yb2nqslfysgnfq4tumcnvwpbyxa4bm_m6g-xxhg1ieghhdtyleyaasddealw_wcb&slingshot=1852'
}

# Get response.
response = requests.request(
    'POST',
    'https://realtime.oxylabs.io/v1/queries',
    auth=('user', 'pass1'),
    json=payload,
)

# Instead of response with job status and results url, this will return the
# JSON response with the result.
pprint(response.json())
```
Find code examples for other programming languages [**here**](https://github.com/oxylabs/priceline-scraper/tree/main/code%20examples)

### Output Example
```json
{
  "results": [
    {
      "content": "<!DOCTYPE html><html lang=\"en\"><head><meta charSet=\"utf-8\"/><meta http-equiv=\"X-UA-Compatible\" conte ... </html>",
      "created_at": "2023-12-18 10:37:58",
      "updated_at": "2023-12-18 10:38:01",
      "page": 1,
      "url": "https://www.priceline.com/hotels?semprod=brand&refid=plgooglecpcbsl&refclickid=d%3ac%7c10941049094%7c460243569023%7cpriceline%7ce%7cg%7ckwd-10842441%7c9062284&gad_source=1&gclid=cj0kcqiayewrbhddarisagp1mwt8yb2nqslfysgnfq4tumcnvwpbyxa4bm_m6g-xxhg1ieghhdtyleyaasddealw_wcb&slingshot=1852",
      "job_id": "7142462996059549697",
      "status_code": 200
    }
  ]
}
```
With our Priceline Scraper, you can easily obtain public data from any Priceline webpage. Gather the necessary hotel and flight information such as pricing, client reviews, or detailed descriptions to evaluate the travel and lodging industry and gain a competitive edge. For any enquiries, feel free to connect with our support team via live chat or email us at support@oxylabs.io.

## Practical use cases

| Use case | What you collect |
| --- | --- |
| Rate monitoring | Published rates for a property or a market across a booking window |
| Discount measurement | Express Deal prices beside named rates in the same area, which sizes the opaque discount |
| Competitive benchmarking | How a hotel is priced against its local set on the same dates |
| Availability tracking | Which properties and room types appear for a destination, and when they disappear |
| Cancellation and rate terms | The conditions attached to each rate, which decide whether two prices are comparable |
| Multi-vertical sampling | Hotel, car and flight results for the same trip from one source |

## Why choose Oxylabs?

- **Access handled for you:** JavaScript rendering, proxy rotation and traffic challenges are the service's problem, not your code's.
- **Built for scale:** the same infrastructure behind millions of daily requests, with a 195+ country proxy pool underneath.
- **Output you can use:** Markdown, HTML, structured JSON or a screenshot, chosen per request.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=priceline-scraper&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### What are Express Deals and can I collect them?

Express Deals are opaque listings: the property is hidden until you book, so the page shows a star rating, a neighbourhood and a price instead of a name. The listings are public and collectable, but you cannot resolve them to a named hotel from the page alone.

### Do I need to send dates?

Yes, for anything price-related. Priceline prices depend on check-in and check-out dates and party size, and a URL without them returns a default view rather than a bookable rate.

### Does it render JavaScript?

Yes. Search results load client-side, so request a rendered page. The example below handles that through the Universal source.

### Can I collect flights and cars too?

Yes, both are public pages on the same site. They have different page structures from hotels, so expect a parser per vertical.

### Is scraping Priceline legal?

Collecting publicly available information is generally permitted, but it depends on your jurisdiction, the data and your use of it. Review the site's terms and take your own legal advice.

## Learn more

- [Priceline Scraper API](https://oxylabs.io/products/web-api/scrape/targets/priceline?utm_source=github&utm_medium=referral&utm_content=priceline-scraper&groupid=877) — the product page for this target
- [Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=priceline-scraper&groupid=877) — parameters, sources and response formats
- [All scraping targets](https://oxylabs.io/products/web-api/scrape?utm_source=github&utm_medium=referral&utm_content=priceline-scraper&groupid=877) — other travel and web targets
- [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=priceline-scraper&groupid=877) — usage, credentials and live chat

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=priceline-scraper&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.

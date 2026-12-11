# Amazon ASIN Scraper

[![Amazon_scraper (1)](https://github.com/oxylabs/amazon-asin-scraper/blob/main/23-Amazon-asin-scraper.png)](https://oxylabs.io/products/web-api/scrape/ecommerce/amazon?utm_source=github&utm_medium=referral&utm_content=amazon-asin-scraper&utm_campaign=banner&groupid=877) 

<p align="left">
  <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=amazon-asin-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%9A%80_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
  <a href="https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=amazon-asin-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%9A_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
  <a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=amazon-asin-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%8A_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
  <a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
  <a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
</p>

- [Amazon ASIN Scraper](#amazon-asin-scraper)
    + [Free Amazon ASIN Scraper](#free-amazon-asin-scraper)
    + [Prerequisites](#prerequisites)
    + [Installation](#installation)
    + [Retrieving the URL of an Amazon page to scrape prices from](#retrieving-the-url-of-an-amazon-page-to-scrape-prices-from)
    + [Scraping Amazon product ASIN codes](#scraping-amazon-product-asin-codes)
    + [Retrieved data](#retrieved-data)
    + [Notes](#notes)
    + [Scraping with Oxylabs API](#scraping-with-oxylabs-api)
  * [How it works](#how-it-works)
    + [Output Example](#output-example)
  * [What is an Amazon ASIN?](#what-is-an-amazon-asin)
  * [Practical use cases](#practical-use-cases)
  * [Why choose Oxylabs?](#why-choose-oxylabs)
  * [FAQ](#faq)
  * [Learn more](#learn-more)
  * [Contacts](#contacts)

In this tutorial, we'll demonstrate how to collect Amazon ASIN (Standard Identification Number) data for free. 

If you need this data on a bigger scale, please refer to the 2nd part of the tutorial, where we use Oxylabs API for extracting this data. 

## What is an Amazon ASIN?

An ASIN (Amazon Standard Identification Number) is the ten-character code Amazon gives every
product, for example `B096N2MV3H`. It appears in the product URL after `/dp/`, and it is the key
that ties a listing to its price, offers, reviews and sellers. Collect the ASINs on a category or
search page and you have the index you need to pull everything else about those products.

An Amazon ASIN scraper gathers those codes for you. This repository covers two ways to do it: the
free Python tool below, for a single page, and the Oxylabs API, which returns parsed Amazon results
at scale.

### Free Amazon ASIN Scraper

A free tool used to get Amazon ASIN numbers for a provided Amazon department page.

### Prerequisites

To run this tool, you need to have Python 3.11 installed in your system.

### Installation

Open up a terminal window, navigate to this repository and run this command:

```make install```

### Retrieving the URL of an Amazon page to scrape prices from

First off, open up Amazon and select a department from which you want to scrape prices for products. 

For this example, we'll be using the `Headphones` department.

<img width="1008" alt="image" src="https://github.com/user-attachments/assets/1f20d5c2-59d6-4a97-b9af-2bef40b0fd40" />

After the page loads, simply copy the URL in the browser and save it. We'll need it for scraping ASIN codes.

### Scraping Amazon product ASIN codes

To get ASIN codes from products listed on the department page you chose, simply run this command in your terminal:

```make scrape URL="<amazon_department_page_url>"```

With the URL we retrieved earlier, the command would look like this:

```make scrape URL="https://www.amazon.com/s?i=specialty-aps&bbn=16225009011&rh=n%3A%2116225009011%2Cn%3A172541&ref=nav_em__nav_desktop_sa_intl_headphones_0_2_6_8"```

Make sure to surround the URL with quotation marks, otherwise the tool might have trouble parsing it.

After running the command, your terminal should look something like this:

<img width="1023" alt="image" src="https://github.com/user-attachments/assets/ba3349e4-861f-4a33-8a1e-f15d5efef663" />

### Retrieved data

After the tool has finished running, you should see a file named `amazon_asin_data.csv` in your directory.

The generated CSV file contains data with these columns inside it:

- `title` - The title of the product.
- `url` - The URL pointing to the product's Amazon page.
- `asin_code` - The ASIN code of the product.

The data should look something like this:

<img width="935" alt="image" src="https://github.com/user-attachments/assets/07d6f192-22f7-46ca-af27-366740c1563e" />

### Notes

In case the code doesn't work or your project is of bigger scale, please refer to the second part of the tutorial. There, we showcase how to scrape public data with Oxylabs Scraper API.

### Scraping with Oxylabs API

Now, we'll demonstrate how to collect Amazon ASIN data with [Oxylabs API](https://oxylabs.io/products/web-api/scrape?utm_source=github&utm_medium=referral&utm_content=amazon-asin-scraper&groupid=877). Keep in mind that you'll need an active subscription for this part. 

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment. 

> **About this guide:** Web Scraper API is currently available to existing customers only — the documentation now lists it as *Web Scraper API (Classic)*. It is kept for customers who already use Web Scraper API. If you are new to Oxylabs, use [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=amazon-asin-scraper&groupid=877) and the [Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=amazon-asin-scraper&groupid=877) instead.

## How it works

You can retrieve Amazon ASIN numbers by sending a request to our API,
which will return the results in JSON, HTML, or Markdown format.

### **Python code example**

The below code sample shows how you can get parsed Amazon results with
product ASINs in JSON format:

```python
import requests
from pprint import pprint

# Structure payload.
payload = {
   'source': 'amazon_search',
   'query': 'nintendo',
   'user_agent_type': 'desktop',
   'parse': True,
   'domain': 'com',
   'geo_location': '10020',
   'locale': 'en-us',
   'start_page': '1',
   'pages': '1'
}

# Get a response.
response = requests.request(
    'POST',
    'https://realtime.oxylabs.io/v1/queries',
    auth=('USERNAME', 'PASSWORD'), #Your credentials go here
    json=payload,
)

# Instead of response with job status and results url, this will return the
# JSON response with results.
pprint(response.json())

```

Visit our
[<u>documentation</u>](https://developers.oxylabs.io/api-targets/e-commerce/amazon?utm_source=github&utm_medium=referral&utm_content=amazon-asin-scraper&groupid=877)
for more details and code examples on using Oxylabs’ Amazon Scraper API.

### Output Example

Here's a partial output sample that includes paid and organic Amazon search results:

```json
{
  "results": [
    {
      "content": {
        "url": "https://www.amazon.com/s?k=nintendo&page=1",
        "page": 1,
        "pages": 1,
        "query": "nintendo",
        "results": {
          "paid": [
            {
              "pos": 1,
              "url": "/sspa/click?ie=UTF8&spc=MTo0OTQyODU2MjAxNjE4NzQwOjE2OTA1MzMwNDM6c3BfYXRmOjIwMDE0MzU3MzAzMTQ5ODo6MDo6&url=/Sonic-Origins-Plus-Nintendo-Switch/dp/B0BZFGSY5W/ref=sr_1_1_sspa?keywords=nintendo&qid=1690533043&sr=8-1-spons&sp_csd=d2lkZ2V0TmFtZT1zcF9hdGY&psc=1",
              "asin": "B0BZFGSY5W",
              "price": 29.99,
              "title": "Sonic Origins Plus - Nintendo Switch",
              "rating": 4,
              "currency": "USD",
              "is_prime": false,
              "url_image": "https://m.media-amazon.com/images/I/81NUog-gECL._AC_UY218_.jpg",
              "variations": [
                {
                  "price": 29.99,
                  "title": "Nintendo Switch",
                  "not_available": false,
                  "price_strikethrough": 39.99
                }
              ],
              "best_seller": false,
              "price_upper": 29.99,
              "is_sponsored": true,
              "manufacturer": "SEGA",
              "sales_volume": "2K+ bought in past month",
              "pricing_count": 1,
              "reviews_count": 0,
              "is_amazons_choice": false,
              "price_strikethrough": 39.99,
              "shipping_information": "FREE delivery Wed, Aug 2 Or fastest delivery Mon, Jul 31"
            }
          ],
          "organic": [
            {
              "pos": 4,
              "url": "/Nintendo-eShop-Gift-Card-Digital/dp/B01LYOCVZF/ref=sr_1_4?keywords=nintendo&qid=1690533043&sr=8-4",
              "asin": "B01LYOCVZF",
              "price": 20,
              "title": "$20 Nintendo eShop Gift Card [Digital Code]",
              "rating": 4.7,
              "currency": "USD",
              "is_prime": false,
              "url_image": "https://m.media-amazon.com/images/I/71cj5cNm7ZL._AC_UY218_.jpg",
              "variations": [
                {
                  "asin": "B01LYOCVZF",
                  "price": 20,
                  "title": "Nintendo Switch",
                  "not_available": false
                }
              ],
              "best_seller": false,
              "price_upper": 20,
              "is_sponsored": false,
              "manufacturer": "Nintendo",
              "pricing_count": 1,
              "reviews_count": 0,
              "is_amazons_choice": false
            }
          ],
          "suggested": [],
          "amazons_choices": [...],
          "instant_recommendations": []
        },
        "parse_status_code": 12000,
        "total_results_count": 60000
      },
      "created_at": "2023-07-28 08:30:35",
      "updated_at": "2023-07-28 08:30:44",
      "page": 1,
      "url": "https://www.amazon.com/s?k=nintendo&page=1",
      "job_id": "7090609474792097793",
      "status_code": 200,
      "parser_type": ""
    }
  ]
}

```


Looking to scrape more other Amazon data? [Amazon Scraper](https://github.com/oxylabs/amazon-scraper), [Handle Amazon CAPTCHA](https://github.com/oxylabs/how-to-handle-amazon-captcha), [How to Scrape Amazon Prices](https://github.com/oxylabs/how-to-scrape-amazon-prices), [Scraping Amazon Product Data](https://github.com/oxylabs/how-to-scrape-amazon-product-data)

## Practical use cases

| Use case | What the ASINs are for |
| --- | --- |
| Building a product index | A list of ASINs per category or keyword to feed into price and offer tracking |
| Price and offer monitoring | Look up each ASIN's current price, Buy Box and competing offers |
| Competitor catalogue mapping | See which ASINs a competitor sells and when new ones appear |
| Catalogue matching | Match your own SKUs to Amazon listings through their ASINs |
| Review and rating tracking | Follow ratings per ASIN over time |
| Market and assortment research | Measure how many products rank for a search term, and which |

## Why choose Oxylabs?

- **Any Amazon marketplace:** collect ASINs from any domain, with proxies in 195 countries.
- **Built-in proxy management:** a 177M+ rotating proxy pool across 195 countries, so you don't manage IPs yourself.
- **Access handled for you:** CAPTCHA handling, JavaScript rendering and AI-driven fingerprinting are included.
- **Structured output on demand:** results as clean JSON, HTML or Markdown, instead of parsing raw pages yourself.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=amazon-asin-scraper&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

## FAQ

### Where do I find a product's ASIN?

In the product URL, right after `/dp/` — for example `amazon.com/dp/B096N2MV3H`. It is also listed
in the product information table on the listing page.

### Is it legal to scrape Amazon ASINs?

Scraping publicly available data is generally allowed, but the answer depends on your jurisdiction,
the data you collect and how you use it. Respect Amazon's terms, avoid personal data and get legal
advice for your specific project.

### Can I collect ASINs from any Amazon marketplace?

Yes. Set the `domain` parameter for the marketplace you want — `com`, `co.uk`, `de`, `co.jp` and so
on — and the results come from that site.

### Should I use the free tool or the API?

Use the free tool for a single page and small volumes. Use the API when you need many pages,
several marketplaces, or reliable access without maintaining proxies.

### What can I do with an ASIN once I have it?

Query the product, offer listing, reviews or seller endpoints with it. The ASIN is the identifier
every Amazon endpoint accepts.

## Learn more

- [Oxylabs Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=amazon-asin-scraper&groupid=877) — all parameters and request samples.
- [Web API pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=amazon-asin-scraper&groupid=877)
- [All Oxylabs integrations](https://oxylabs.io/resources/integrations?utm_source=github&utm_medium=referral&utm_content=amazon-asin-scraper&groupid=877)

Other Amazon repositories: [Amazon Scraper](https://github.com/oxylabs/amazon-scraper), [Scraping Amazon Product Data](https://github.com/oxylabs/how-to-scrape-amazon-product-data), [How to Scrape Amazon Prices](https://github.com/oxylabs/how-to-scrape-amazon-prices), [Handle Amazon CAPTCHA](https://github.com/oxylabs/how-to-handle-amazon-captcha)

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=amazon-asin-scraper&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.

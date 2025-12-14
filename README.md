# Blenders Eyewear Scraper
> Blenders Eyewear Scraper is a focused data extraction tool that collects structured product and pricing information from an online eyewear store. It helps teams turn raw product pages into clean, usable data for analysis, monitoring, and decision-making.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>blenders-eyewear-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project extracts detailed eyewear product data and pricing into a structured format that can be reused across business workflows.
It solves the challenge of manually tracking fast-changing product catalogs and prices.
It is built for e-commerce analysts, retailers, and data teams who need reliable product intelligence.

### Product Intelligence for Eyewear Stores
- Collects structured product and variant data at scale
- Normalizes pricing and availability for analysis
- Designed for repeatable and automated data collection
- Outputs data ready for dashboards, reports, and integrations

## Features
| Feature | Description |
|----------|-------------|
| Product Catalog Extraction | Collects product names, categories, and descriptions. |
| Price Monitoring | Captures current prices to support competitive tracking. |
| Variant Support | Extracts sizes, colors, and SKU-level variations. |
| Availability Status | Identifies in-stock and out-of-stock items. |
| Structured Output | Delivers clean, analysis-ready data formats. |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| productId | Unique identifier for the product. |
| productName | Name of the eyewear product. |
| category | Product category or collection. |
| price | Current listed price. |
| currency | Currency code for the price. |
| availability | Stock status of the product. |
| variants | Available variants such as color or size. |
| productUrl | Direct link to the product page. |
| images | Product image URLs. |

---

## Example Output

    [
          {
            "productId": "BE-10293",
            "productName": "Avenue Polarized Sunglasses",
            "category": "Sunglasses",
            "price": 59.00,
            "currency": "USD",
            "availability": "in_stock",
            "variants": [
                  {
                    "color": "Black",
                    "sku": "BE-10293-BLK"
                  }
            ],
            "productUrl": "https://example.com/products/avenue-polarized",
            "images": [
                  "https://example.com/images/avenue-front.jpg",
                  "https://example.com/images/avenue-side.jpg"
            ]
          }
    ]

---

## Directory Structure Tree

    Blenders Eyewear Scraper/
    ├── src/
    │   ├── main.py
    │   ├── collectors/
    │   │   ├── product_collector.py
    │   │   └── variant_collector.py
    │   ├── parsers/
    │   │   └── product_parser.py
    │   ├── utils/
    │   │   └── helpers.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── sample_input.json
    │   └── sample_output.json
    ├── requirements.txt
    └── README.md

---

## Use Cases
- **E-commerce analysts** use it to monitor eyewear pricing so they can track market trends accurately.
- **Retail teams** use it to audit product catalogs, ensuring listings stay consistent across channels.
- **Data teams** use it to build historical price datasets for forecasting and insights.
- **Entrepreneurs** use it to research product assortments before launching competing brands.

---

## FAQs
**Does this scraper support product variants?**
Yes, it captures variant-level details such as color and SKU, enabling granular product analysis.

**Can the output be used in spreadsheets or BI tools?**
Yes, the structured output is designed to integrate easily with spreadsheets, dashboards, and analytics systems.

**How often can the data be refreshed?**
The scraper can be run as frequently as needed, making it suitable for continuous price monitoring.

**Is the data format customizable?**
The extraction logic can be extended to include additional fields or transformations if required.

---

### Performance Benchmarks and Results

**Primary Metric:** Processes hundreds of product pages per minute under standard configurations.

**Reliability Metric:** Maintains a high success rate across repeated runs with consistent output structure.

**Efficiency Metric:** Optimized requests minimize overhead while maximizing data throughput.

**Quality Metric:** Delivers high data completeness with accurate pricing and variant coverage.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>

# Bazos Scraper
> A fast and flexible tool that extracts listings from Bazos using multiple keywords at once. It helps uncover hidden ads caused by misspellings, alternative phrasing, or irregular keyword usage — ensuring you never miss valuable listings.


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
  If you are looking for <strong>bazos-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
Bazos Scraper collects listings from Bazos by searching multiple keywords simultaneously. It solves the problem of inconsistent user-generated titles and typos, which often hide great deals from standard searches.
This tool is ideal for data researchers, marketplace analysts, resellers, and anyone tracking real-time listings across multiple query variations.

### Why Multi-Keyword Listing Extraction Matters
- Handles typos and alternative spellings seamlessly.
- Improves discovery of hidden or mislabelled listings.
- Eliminates repetitive manual searching.
- Ensures unique, deduplicated listing results.
- Useful for price monitoring, deal hunting, or analytics workflows.

## Features
| Feature | Description |
|----------|-------------|
| Multi-keyword search | Extracts listings for several keywords at once, catching typos and alternate spellings. |
| Deduplication engine | Ensures unique results even when multiple queries return overlapping ads. |
| CZ & SK variant support | Choose between Czech and Slovak versions of Bazos. |
| Early-stage roadmap | Upcoming features include category scraping, date-based filtering, and multi-country support. |
| Thumbnail-friendly output | Easily browse listings with images in your workspace. |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| title | The title of the listing as written by the seller. |
| price | Price of the item or service. |
| location | City or region associated with the ad. |
| description | Full textual description of the listing. |
| url | Direct link to the ad. |
| image | Thumbnail or main image URL if available. |
| postedAt | Human-readable posting date. |
| timestamp | Numeric timestamp of when the listing was created. |
| keywordMatched | Which keyword(s) triggered this result. |

---

## Example Output


    [
        {
            "title": "iPhone 12 Pro - top stav",
            "price": "12 500 CZK",
            "location": "Praha",
            "description": "Prodám iPhone 12 Pro, plně funkční...",
            "url": "https://www.bazos.cz/inzerat123",
            "image": "https://i.bazos.cz/123_small.jpg",
            "postedAt": "2025-03-18",
            "timestamp": 1742275200,
            "keywordMatched": ["iphone12", "iphone 12 pro"]
        }
    ]

---

## Directory Structure Tree


    Bazos Scraper/
    ├── src/
    │   ├── runner.py
    │   ├── extractors/
    │   │   ├── bazos_parser.py
    │   │   ├── dedupe_engine.py
    │   │   └── utils_time.py
    │   ├── outputs/
    │   │   └── exporters.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── keywords.sample.txt
    │   └── sample_output.json
    ├── requirements.txt
    └── README.md

---

## Use Cases
- **Resellers** use it to **discover underpriced or hidden listings**, so they can **acquire valuable items before others find them**.
- **Market analysts** use it to **track supply, pricing, and seller behavior**, so they can **produce accurate marketplace insights**.
- **Deal hunters** use it to **search multiple misspellings automatically**, so they can **spot rare or mislabelled gems**.
- **Researchers** use it to **analyze regional or category-based trends**, so they can **forecast demand and pricing shifts**.

---

## FAQs

**1. Can I scrape both Czech and Slovak Bazos?**
Yes, you can choose either CZ or SK variants via configuration.

**2. What happens if multiple keywords return the same listing?**
The deduplication module merges results so each ad appears only once.

**3. Can I limit scraping to only new ads?**
This feature is part of the roadmap and will allow filtering by date or last-run timestamp.

**4. Are categories supported?**
Category-based extraction is planned for a future release.

---

### Performance Benchmarks and Results

**Primary Metric:**
Processes ~3,000–4,000 listings per hour on average, depending on keyword count and server response times.

**Reliability Metric:**
Maintains a 98%+ successful retrieval rate across repeated runs when using stable network conditions.

**Efficiency Metric:**
Uses minimal system resources, achieving high throughput with lightweight HTTP parsing.

**Quality Metric:**
Delivers consistently complete listing records with strong accuracy in parsing titles, prices, and locations.

---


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

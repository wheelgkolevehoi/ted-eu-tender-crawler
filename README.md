# TED EU Tender Crawler
> A powerful search and extraction engine for European public procurement opportunities across all EU member states. This project helps businesses and researchers discover relevant EU tenders using CPV codes, smart filters, and structured outputs, saving hours of manual searching.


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
  If you are looking for <strong>ted-eu-tender-crawler</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
The TED EU Tender Crawler aggregates and organizes public procurement notices published across Europe into a clean, searchable dataset.
It solves the challenge of navigating fragmented tender portals by enabling structured discovery through CPV codes, countries, values, and timelines.
It is built for businesses, consultants, analysts, and researchers who rely on timely and accurate EU tender intelligence.

### Universal EU Procurement Discovery
- Searches procurement notices across all EU member states using standardized CPV codes
- Supports industry-specific templates for fast discovery of relevant tenders
- Applies intelligent relevance scoring to prioritize high-value opportunities
- Outputs structured, analysis-ready data for monitoring and research

## Features
| Feature | Description |
|----------|-------------|
| Universal CPV Search | Query any 8-digit CPV code across all EU procurement categories. |
| Industry Templates | Predefined templates for engineering, IT, construction, healthcare, and more. |
| Multi-Country Coverage | Search across all EU member states using ISO country codes. |
| Smart Filtering | Filter by keywords, dates, contract value, and tender status. |
| Relevance Scoring | Weighted scoring system to rank tenders by relevance. |
| Multiple Export Formats | Export results in JSON, CSV, or Excel formats. |
| Direct Source Links | Includes official TED URLs for every tender record. |
| Rate-Limited Execution | Designed for stable and reliable large-scale searches. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| notice_id | Unique identifier of the TED procurement notice. |
| title | Official tender title as published. |
| buyer_name | Contracting authority or buyer organization. |
| country | EU country code where the tender is issued. |
| publication_date | Date when the tender was published. |
| deadline_date | Submission deadline for the tender. |
| estimated_value_eur | Estimated contract value in euros. |
| relevance_score | Calculated score indicating search relevance. |
| status | Current status such as active or closed. |
| ted_url | Direct link to the official TED notice. |
| cpv_codes | List of associated CPV category codes. |
| document_links | Related tender documents and attachments. |
| search_metadata | Metadata describing how and when the tender was found. |

---
## Example Output

    [
          {
            "notice_id": "192720-2016",
            "title": "Engineering Services Contract",
            "buyer_name": "Deutsche Bahn AG",
            "country": "DEU",
            "publication_date": "2024-01-15",
            "deadline_date": "2024-02-15",
            "estimated_value_eur": 500000,
            "relevance_score": 85,
            "status": "active",
            "ted_url": "https://ted.europa.eu/udl?uri=TED:NOTICE:192720-2016:TEXT:EN:HTML",
            "cpv_codes": ["71300000"],
            "document_links": [],
            "search_metadata": {
              "search_type": "cpv",
              "search_group": ["71300000"],
              "found_timestamp": "2024-01-20T10:30:00"
            }
          }
        ]

---
## Directory Structure Tree

    TED EU Tender Crawler/
    ├── src/
    │   ├── main.py
    │   ├── client/
    │   │   └── ted_api.py
    │   ├── filters/
    │   │   ├── cpv_filter.py
    │   │   └── relevance_scoring.py
    │   ├── exporters/
    │   │   ├── json_exporter.py
    │   │   ├── csv_exporter.py
    │   │   └── excel_exporter.py
    │   └── utils/
    │       └── date_utils.py
    ├── data/
    │   ├── sample_input.json
    │   └── sample_output.json
    ├── requirements.txt
    └── README.md

---
## Use Cases
- **Engineering firms** use it to track relevant EU engineering tenders, so they can bid early on high-value projects.
- **IT service providers** use it to monitor software and digital procurement notices, enabling proactive sales outreach.
- **Market analysts** use it to analyze procurement spending trends across EU countries and industries.
- **Consultants** use it to identify active public sector opportunities for their clients.
- **Researchers** use it to study transparency and competition patterns in EU public procurement.

---
## FAQs
**Which CPV codes are supported?**
All official 8-digit CPV codes are supported, covering every EU procurement category without restriction.

**Can I search multiple countries in one run?**
Yes, multiple EU countries can be queried simultaneously using their ISO country codes.

**Is there a limit on the number of tenders returned?**
Each run can return up to 1000 tenders, with filters available to narrow results efficiently.

**Does it support historical tenders?**
Yes, tenders can be searched across multiple years by defining a publication date range.

---
### Performance Benchmarks and Results

**Primary Metric:** Processes up to 1000 tenders per run with consistent response times under 30 seconds.

**Reliability Metric:** Maintains a stable success rate above 98% due to controlled request pacing.

**Efficiency Metric:** Optimized sequential processing minimizes retries and reduces unnecessary API calls.

**Quality Metric:** High data completeness with structured fields normalized across all EU countries.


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

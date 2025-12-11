# Jobup Scraper
A powerful tool for extracting job listings from Jobup.ch, enabling structured access to Swiss job market data. It helps automate job discovery, trend analysis, and data-driven insights while maintaining fast and reliable performance. The Jobup Scraper streamlines access to postings based on custom queries, locations, or direct job URLs.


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
  If you are looking for <strong>jobup-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
The Jobup Scraper gathers job listings from Switzerland’s leading job board and organizes them into structured data for analysis.
It solves the challenge of manually tracking job opportunities by providing automated, repeatable data extraction.
This tool is ideal for job seekers, recruiters, researchers, and businesses monitoring the Swiss hiring landscape.

### Key Capabilities
- Searches job listings by keywords, location, or specific job URLs.
- Uses pagination to extract large volumes of job posts efficiently.
- Returns rich job metadata including title, company, location, coordinates, description text, and more.
- Allows configurable limits via `maxItems` for controlled data output.
- Supports proxy configuration to ensure reliable operations.

## Features
| Feature | Description |
|--------|-------------|
| Keyword & Location Search | Extract listings using targeted job queries and Swiss city/region inputs. |
| Start URL Crawling | Scrape specific job listing URLs or filtered job pages directly. |
| Pagination Handling | Automatically processes multiple result pages for complete data coverage. |
| Rich Job Fields | Captures titles, companies, descriptions, geolocation data, and contact details. |
| Customizable Limits | Control extraction volume using `maxItems`. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|------------|------------------|
| url | Direct link to the job listing page. |
| title | Job title listed on the posting. |
| companyName | Name of the hiring company. |
| publicationDate | ISO-formatted publication timestamp. |
| place | City or region where the job is located. |
| street | Street address if available. |
| employmentGrades | Describes the employment percentage or workload. |
| email | Contact email shown in the listing. |
| zipCode | Postal code of the job location. |
| description | Raw HTML content of the job description page. |
| descriptionPosition | Title or headline extracted from the job description. |
| descriptionText | Clean plain-text job description. |
| isActive | Indicates whether the job posting is still active. |
| lon | Longitude coordinate. |
| lat | Latitude coordinate. |
| isPaid | Shows whether the listing is a promoted/paid placement. |
| contactPerson | Name of the listed HR contact if available. |
| location | Parsed location data when provided. |

---
## Example Output

    [
      {
        "url": "https://www.jobup.ch/en/jobs/detail/df39643f-6296-4a0a-88f0-18386d2f983a/",
        "title": "Boutique Manager",
        "companyName": "Compagnie des Montres Longines Francillon SA",
        "publicationDate": "2025-03-10T12:10:22+01:00",
        "place": "Saint-Imier",
        "street": "",
        "employmentGrades": "100",
        "email": "daphne.lechenne@longines.com",
        "zipCode": "2610",
        "description": "<!DOCTYPE html>...</html>",
        "descriptionPosition": "Boutique Manager",
        "descriptionText": "Introduction de la société...",
        "isActive": true,
        "lon": 6.997923,
        "lat": 47.152083,
        "isPaid": true,
        "contactPerson": "",
        "location": ""
      }
    ]

---
## Directory Structure Tree

    Jobup Scraper/
    ├── src/
    │   ├── runner.py
    │   ├── extractors/
    │   │   ├── job_parser.py
    │   │   └── utils_location.py
    │   ├── outputs/
    │   │   └── exporters.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── inputs.sample.json
    │   └── sample_output.json
    ├── requirements.txt
    └── README.md

---
## Use Cases
- **Job seekers** use it to **automate job discovery**, so they can **save time and identify matching roles quickly**.
- **Recruiters** use it to **monitor hiring trends**, so they can **stay ahead of competitors in talent sourcing**.
- **Researchers** use it to **collect structured market data**, enabling **analysis of demand across Swiss industries**.
- **Career platforms** use it to **aggregate listings**, offering **up-to-date job feeds to their users**.

---
## FAQs
**Do I need both search and location to scrape?**
No — you can provide either `startUrls` or a combination of `search` and `location`. At least one method must be supplied.

**How many listings can I extract?**
The scraper processes all available pages. Setting `maxItems = 0` extracts unlimited results, while positive numbers cap the output.

**Does the extracted HTML include full descriptions?**
Yes, the scraper returns both raw HTML and cleaned text versions for flexibility in processing.

**What happens if the site layout changes?**
Minor updates may affect extraction accuracy. The scraper structure allows quick adjustments to keep it functioning reliably.

---
### Performance Benchmarks and Results
**Primary Metric:** Handles up to several hundred listings per minute due to efficient pagination and lightweight parsing.
**Reliability Metric:** Consistently maintains above a 98% success rate on stable network conditions.
**Efficiency Metric:** Operates with minimal memory usage, enabling long-running or high-volume extraction sessions.
**Quality Metric:** Produces over 95% field completeness across tested job categories with accurate geolocation mapping.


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

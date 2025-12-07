---
name: newsletter-funding-extractor
description: Extracts Australian startup funding data from newsletter URLs and automatically pushes to Google Sheets. Use when processing startup newsletter links (like Overnight Success, TechCrunch, etc.) to extract company funding announcements. Specifically designed for Australian companies that received funding, capturing company name, founders, funding amount, investors, and website details.
---

# Newsletter Funding Extractor

This skill extracts startup funding data from newsletter URLs and automatically populates a Google Sheets spreadsheet for downstream processing with Freckle and Apollo.

## Core Workflow

When user provides a newsletter URL:

1. **Fetch content** using `requests` or similar web scraping
2. **Parse funding announcements** - look for funding rounds, investment news
3. **Filter for Australian companies** - only include Australia-based startups
4. **Extract required data:**
   - Company Name
   - Website URL
   - Founders (names if listed)
   - Funding Amount
   - Investors/Lead investors
5. **Enrich with LinkedIn URLs:**
   - For each founder, search for their personal LinkedIn profile
   - Use web search: "[First Name] [Last Name] [Company Name] LinkedIn"
   - Add LinkedIn URL to the data (leave blank if not found)
6. **Push to Google Sheets** - append new rows to standing spreadsheet

## Target Google Sheet

**Sheet Name:** `Newsletter_Funding_Prospects`

**Columns:**
- A: First Name (primary founder)
- B: Last Name (primary founder)
- C: Company Name
- D: Website
- E: Funding Amount
- F: Investors
- G: Title (defaults to "Co-Founder")
- H: Status (defaults to "New")
- I: Email (blank - for Freckle enrichment)
- J: Personal LinkedIn (founder's LinkedIn profile URL)

## Implementation Steps

1. Use `web_search` or `requests` to fetch newsletter content
2. Parse HTML/text to identify funding announcements
3. Extract company details using pattern matching or LLM parsing
4. Filter for Australian companies (look for "Australia", "Sydney", "Melbourne", etc.)
5. Split founder names into first/last name fields
6. For each founder, search LinkedIn:
   - Use web search: "[First Name] [Last Name] [Company Name] LinkedIn"
   - Extract LinkedIn profile URL from search results
   - Format: https://www.linkedin.com/in/[profile-name]
   - Leave blank if profile not found
7. Use Google Sheets API to append rows

## Error Handling

- Report if newsletter URL is inaccessible
- Handle cases where no Australian companies found
- Validate that required fields (company name, website) are present
- Confirm successful Google Sheets update

## Usage Examples

```
User: "Extract funding from https://www.overnightsuccess.vc/p/15th-november-2025"
User: "Process this TechCrunch newsletter for Australian startups: [URL]"
User: "Add funding data from this newsletter to my sheet: [URL]"
```

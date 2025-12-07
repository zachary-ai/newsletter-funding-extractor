# Newsletter Funding Extractor - Claude Code Skill

Extracts Australian startup funding data from newsletters and automatically enriches with LinkedIn URLs.

## What It Does

- Parses newsletter URLs (or PDFs) for Australian startup funding announcements
- Extracts company name, founders, funding amount, investors, website
- **Automatically finds personal LinkedIn URLs** for each founder
- Outputs to CSV format for Google Sheets integration

## Usage

```bash
claude "Extract funding from https://www.overnightsuccess.vc/p/15th-november-2025"
```

Or with PDFs:

```bash
claude "Process this newsletter PDF for Australian startups: /path/to/newsletter.pdf"
```

## Output Format

CSV with the following columns:
- First Name
- Last Name
- Company Name
- Website
- Funding Amount
- Investors
- Title (defaults to "Co-Founder")
- Status (defaults to "New")
- Email (blank - for Freckle enrichment)
- **Personal LinkedIn** (automatically found)

## Success Rates

Based on testing with Australian startups:
- LinkedIn URL match rate: **93%+** (29/31 founders)
- Works best with recent funding announcements
- Australian founders typically have public LinkedIn profiles

## Installation

```bash
claude skills install newsletter-funding-extractor.skill
```

## Integration Workflow

This skill is designed to work with:
1. **Google Sheets** - CSV output imports directly
2. **Freckle** - Email enrichment via webhook
3. **Apollo** - CRM and email sequencing
4. **Zapier/n8n** - Automation orchestration

See `WORKFLOW.md` for complete setup guide.

## Features

- **Automatic LinkedIn enrichment** - No manual research needed
- Filters for Australian companies only
- Handles multiple co-founders per company
- Validates and formats URLs
- Error handling for missing data

## Author

Created for fractional GTM/sales prospecting workflows.

## License

MIT

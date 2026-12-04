# FUTURE_CS_02 – Phishing Email Detection & Awareness System

**Future Interns – Cyber Security Internship, Task 2**
Author: Bianca Rosy Fernandes

## Overview

In this project I analysed 7 real emails, inspected their headers, sender domains and links, classified each one as **Safe**, **Suspicious** or **Phishing**, and wrote prevention guidelines for everyday users.

| Verdict | Count |
|---|---|
| Safe | 1 |
| Suspicious | 1 |
| Phishing | 5 |

## Repository contents

```
FUTURE_CS_02/
├── report/
│   └── Phishing_Detection_and_Awareness_Report.pdf
├── samples/
│   └── screenshots of each analysed email and its header (personal details hidden)
└── README.md
```

## Tools used

| Tool | Purpose |
|---|---|
| Gmail "Show original" | Full headers and SPF / DKIM / DMARC results |
| Google Admin Toolbox – Messageheader | Header route and authentication analysis |
| MXToolbox – Email Header Analyzer | Cross-checking header results |
| VirusTotal / urlscan.io | Checking link reputation without visiting links |
| Text editor | Reading dataset `.eml` files safely as plain text |

## Samples

- **2 emails from my own Gmail spam folder** (Safe and Suspicious examples)
- **5 phishing emails from the public [phishing_pot](https://github.com/rf-peixoto/phishing_pot) dataset**: sample-114, sample-10068, sample-10380, sample-10493, sample-10844

## Analysis approach

Every email was checked in the same order:

1. **Authentication** – SPF, DKIM, DMARC and the mail server's spam score
2. **Sender fields** – From vs Return-Path vs Reply-To, and the sending server
3. **Links** – the real destination of every link vs the claimed sender
4. **Content** – urgency, threats, money or prizes, generic greetings, brand impersonation
5. **Hidden content** – invisible text and tracking pixels in the HTML
6. **Verdict** – Safe, Suspicious or Phishing

**Safety:** no links were clicked and no attachments opened. Dataset emails were read only as plain text, and personal details were removed from all evidence.

## Key findings

| # | Email | Verdict | Main reason |
|---|---|---|---|
| 1 | Google Gemini privacy update | Safe | Genuine google.com email (DMARC p=reject) wrongly placed in spam |
| 2 | "How to ACTUALLY make money online" | Suspicious | Passes all checks, but manipulative bulk marketing |
| 3 | Fake Microsoft sign-in alert | Phishing | Forged microsoft.com sender, caught by DMARC; "report" button emails the scammer |
| 4 | Fake bank transfer (€12,469.90) | Phishing | Random domain, free-money lure, 48-hour deadline |
| 5 | Fake FedEx delivery notice | Phishing | "F-edex" spelling, three unrelated domains, image-only body |
| 6 | Casino free spins | Phishing | Throwaway domain, redirect links, hidden filler text to beat filters |
| 7 | TV-show investment scam | Phishing | Passes all checks because the scammer owns the domain |

**Main lesson:** SPF, DKIM and DMARC show *where* an email came from, not whether the sender is honest. Phishing is identified by combining authentication results, sender fields, link destinations and content.

## Top Do's and Don'ts

- ✅ Check the real sender address, not the display name
- ✅ Hover over links before clicking
- ✅ Check alerts by opening the official app or website yourself
- ❌ Don't enter passwords, codes or card details from an email link
- ❌ Don't click "unsubscribe" in suspicious emails
- ❌ Don't act within a deadline an email sets

The full guidelines are in the report.

# mvp-email-campaign-manager

> Email campaign management dashboard — delivery metrics, automation funnel, inbox monitor, and template library. Backend script included for SendGrid + IMAP integration.

A Next.js frontend paired with a Python backend script. The UI shows a live-looking campaign dashboard; the `email_campaign_manager.py` script handles real SMTP/ESP sending via SendGrid and monitors replies over IMAP.

## Features

- **Campaign dashboard** — delivery rate, open rate, CTR, and time-series charts
- **Automation funnel** — visual flow: initial send → follow-up → reminder
- **Inbox monitor** — incoming replies tagged as lead / question / unsubscribe
- **Template library** — 5 / 10 / 15 / 20-send rotation variants
- **Integration checklist** — SendGrid, Mailgun, and AWS SES setup guide
- **Python backend** — `email_campaign_manager.py` with SendGrid API + IMAP polling

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | Next.js 14, React, Recharts |
| Backend script | Python, SendGrid API, IMAP |
| Styling | CSS Modules |
| Deployment | Vercel (frontend) |

## Getting Started

```bash
npm install
npm run dev   # http://localhost:3000
```

To enable real sending, configure the Python backend:

```bash
cd backend
pip install -r requirements.txt
cp .env.example .env   # add SENDGRID_API_KEY, IMAP credentials
python email_campaign_manager.py
```

## Project Structure

```
├── pages/                  # Dashboard, Campaigns, Templates, Settings
├── src/
│   ├── components/         # Charts, inbox table, template cards
│   └── mock-data/          # Demo data for UI
└── backend/
    └── email_campaign_manager.py
```

## License

MIT

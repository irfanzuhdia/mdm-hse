# HSE Performance Dashboard

A one-screen safety dashboard for a field-services company. The HSE team keeps working in the Google Sheet they already know; this app reads it and shows management the numbers that matter, on a TV in the office or on a phone at the site.

![HSE Performance Dashboard](dashboard.png)

## What it shows

- Total work time, overtime and total hours for the selected period
- Active and current headcount
- Weekly work time vs. overtime chart
- Lagging indicators: LTIFR, fatality, medical injury, first aid, near miss
- The latest incidents with date, type, time lost and remarks

## How it works

```
Google Sheet ──(service account, batchGet)──▶ /api/dashboard ──▶ React page
```

- `lib/google.ts` signs in with a Google service account and reads every range in one `batchGet` call.
- `app/api/dashboard/route.ts` maps sheet ranges to typed fields and parses numbers that arrive formatted ("1,234").
- The page is a Next.js App Router client view built with Tailwind CSS, shadcn/ui and Recharts, laid out to fit both a wall screen and a phone.

The sheet stays the source of truth, so there is no database to run and no data entry to duplicate.

## Stack

Next.js 16 · React 19 · TypeScript · Tailwind CSS 4 · shadcn/ui · Recharts · Google Sheets API · Vercel

## Running it locally

```bash
cp .env.example .env.local   # fill in your own values
npm ci
npm run dev                  # http://localhost:3000
```

Share the spreadsheet with the service account's email (read-only is enough).

## License

The source is published for reference and review. No license is granted to reuse it; ask first.

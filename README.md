# You Name It Luxury

Luxury vehicle and chauffeur enquiry website for Dubai, Sharjah and the UAE.

Live site: https://you-name-it-luxury.onrender.com/

This website is an enquiry and marketing platform, not a vehicle rental
operator. Vehicle availability, quotations, bookings, payments and rental
services are provided directly by the relevant licensed rental company.
No fixed prices are published and no booking is confirmed through the website.

## Structure

- `index.html` — homepage, vehicle categories, FAQs and the WhatsApp enquiry form
- `luxury-chauffeur-airport-transfers-dubai.html` — chauffeur and airport transfer enquiries (DXB/DWC)
- `vehicles/` — dedicated enquiry pages (GMC Yukon, Mercedes V-Class, Sprinter, Maybach)
- `privacy.html` — privacy page for enquiry details
- `images/` — vehicle images (illustrative; they do not confirm supplier stock)
- `sitemap.xml` / `robots.txt` — search engine files; update `lastmod` dates when pages change
- `.github/workflows/indexnow.yml` — IndexNow sitemap submission automation
- `ai-backend/` — Node.js chat assistant backend (see below)

## Enquiries

The enquiry form builds a WhatsApp message with the customer's name, WhatsApp
number, vehicle, date, duration, pickup and destination. Vehicle cards on the
homepage link to the form and pre-select the vehicle where there is no
dedicated vehicle page.

## AI chat backend

`ai-backend/server.js` is a small Node.js HTTP server that answers website
chat messages using OpenRouter. It never invents prices or availability and
directs quotation requests to the enquiry form.

Environment variables:

- `OPENROUTER_API_KEY` — required; without it the assistant returns a fallback message
- `OPENROUTER_MODEL` — optional, defaults to `openrouter/free`
- `PORT` — optional, defaults to `10000`

Limits: 50 chat messages per day in total and 10 per visitor IP per day
(counted in memory, so they reset when the server restarts). Requests to the
AI provider time out after 20 seconds.

## Deployment

The static site and the AI backend are deployed on Render. The homepage chat
widget calls the backend at `https://you-name-it-luxury-ai.onrender.com/api/chat`,
and the backend only accepts requests from the live site origin.

## Maintenance notes

- Keep location wording consistent: Dubai, Sharjah & UAE.
- When adding a vehicle, add it to the homepage cards, the enquiry form
  options, and (for main categories) a dedicated page under `vehicles/`,
  then update `sitemap.xml`.
- Compress new images before committing; aim for well under 200 KB each.

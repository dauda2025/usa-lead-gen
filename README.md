# USA Lead Generation — Sell HVAC / Plumbing / Electrical Leads to Local Businesses

## Best markets found (demand > supply), Dec 2026 evidence

| # | Market | Why demand > supply | Services to lead with |
|---|--------|---------------------|----------------------|
| 1 | **DFW exurbs, TX** — Celina (+24.6% in 1 yr, fastest in US), Princeton +18.1%, Fulshear +21%, Melissa, Anna, Forney, McKinney; Fort Worth +19,512 people (Census Vintage 2025) | New-home surge + Texas heat; 0.78 HVAC/plumbing contractors per 1k homes despite huge volume; Texas = 217k service requests/yr | HVAC replacement & AC repair first, then water heaters, panel/EV |
| 2 | **Phoenix suburbs, AZ** — Queen Creek +8.2%, Surprise, Goodyear, Mesa | 4,608 cooling degree-days (top-3 US), only 0.89 contractors/1k homes (Index #2 AZ); AC is life-safety in summer | AC repair/replacement, heat pumps |
| 3 | **Central FL** — Haines City +10%, Port St. Lucie, Jacksonville | Heat+humidity year-round, storm/roof knock-on plumbing+electrical; FL ranked #6 plumbing/HVAC opportunity | HVAC, plumbing leaks/water heaters, electrical panels |
| 4 | **Charlotte NC / Fort Mill SC + Raleigh** | Charlotte +20,731 people (#1 numeric gain US 2024-25), Fort Mill +6.8%; NC 191 mental-health HPSAs signals general pro shortage too | HVAC, plumbing, electrical in new subdivisions |
| 5 | **Atlanta / Georgia statewide** | Highest plumbing demand-per-plumber in US: 56.9 searches+jobs per plumber (GA), SC 53.8, WV 53.8 | Plumbing first, then HVAC |
| 6 | **Great Lakes / Northeast old housing** — MI, MN, OH, PA, NY, NJ | 60-73% pre-1980 homes, very low contractor density (roofing idx: NY 48, NJ 44); heating failures in winter | Furnace/HVAC, repiping, panel upgrades |

**National proof demand > supply (trades):**
- Searches/mo US: Plumbing **1,906,600**, Electrical **766,200**, HVAC **725,700** (Google Keyword Planner, Nov 2026 rollup). "Plumber near me" alone = 1,000,000/mo.
- 91% of HVAC companies booked/nearly full; 76% report increased demand (Jobber 2026). Only 57 home-service workers per 1,000 households nationally.
- Garage-door repair is the #1 gap in 119 of 386 towns scanned; AC repair #1 in 49 — add later if you expand.
- Senior care & behavioral health have even bigger shortages (4.6M unfulfilled care jobs; 40% of US in Mental Health HPSAs) but are licence/reimbursement-heavy — avoid as a first lead-gen niche.

## What you got in this folder
- `index.html` — **Working lead form** (HVAC / Plumbing / Electrical tabs, city dropdown pre-loaded with the markets above, US phone/email/ZIP validation, required TCPA consent checkbox, saves leads + CSV export, optional instant webhook delivery).
- `BUSINESS-PITCH.md` — Call script, email & SMS templates to sell leads to local companies, pricing guidance, follow-up cadence.
- `markets.csv` — Ranked market data to work from.
- `leads.csv` — Empty template with the exact columns the form produces. Import into any CRM/Sheet.

## Launch in 15 minutes (no code changes beyond 1 line)
1. **Host it free:** drag `index.html` onto Netlify Drop (netlify.com/drop), Vercel, or GitHub Pages. You get a public URL like `your-site.netlify.app`.
2. **Receive leads instantly:** create a free Zapier/Make scenario or Formspree form → Google Sheet / your email / SMS. Paste its webhook URL into `WEBHOOK_URL` at the top of the `<script>` in `index.html`, re-upload. Every submission POSTs as JSON (name, phone, email, service, issue, city, ZIP, urgency, timestamp) and also stays in the browser with a **Download leads (CSV)** button.
3. **Get traffic (pick 1–2 to start):**
   - Google Business Profile + free local Facebook groups / Nextdoor posts per city (e.g. "Celina TX neighbors" groups) linking to the form with the TX city pre-selected.
   - Google Ads (exact "ac repair near me Celina TX" style) once a business pays — CPCs are high ($20-80 for plumbing/HVAC) so only run ads after a signed buyer, or with buyer-funded budget.
   - SEO pages: duplicate the form per city (`/celina-tx-ac-repair/`) changing headline/city list.
4. **Sell the lead:** call 5–10 local companies per city using `BUSINESS-PITCH.md`. Offer first lead free / pay-per-lead, then monthly. Exclusive leads = premium.

## Phone numbers & emails — how you get them (important)
You do **not** buy/scrape personal numbers. Every phone + email in your CRM comes from a person submitting `index.html` and ticking the consent box — that consent is what makes your call/text/email legal (TCPA + CAN-SPAM). Businesses you pitch (companies to sell leads *to*) are contacted at their **public** business phone/email from Google Maps / their website — templates are in `BUSINESS-PITCH.md`.

## Compliance checklist before you scale
- Keep the consent checkbox + privacy wording as-is; log `created_at`, source URL, and consent flag (the form already records all three).
- Only share a lead with the one business the customer requested / you disclosed; don't resell the same phone number repeatedly.
- Honor opt-outs immediately; use a real business name/address in marketing emails; include unsubscribe.
- Verify contractor licences before referring (state licence lookup) — protects you and commands higher prices.
- This is general info, not legal advice; have a US attorney review TCPA/state telemarketing rules if you autodial/text at volume.

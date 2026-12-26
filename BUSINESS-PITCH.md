# Sell the Leads — Call Script, Emails & Pricing

Goal: sign 1–3 HVAC / plumbing / electrical companies per city, then sell them the form submissions (exclusive, by service + ZIP).

## Where to find companies to pitch (public business contacts)
Google Maps / Google search per city+trade (e.g. "HVAC company Celina TX", "plumber Queen Creek AZ") → open the business → call the listed phone, or use the contact email on their website. Filter for: 4.0★+, 50+ reviews, "24/7/emergency" badge, hiring technicians (Jobber: 97% of trade firms are hiring — they *need* jobs to keep techs busy). Avoid one-man shops with no website at first; target 3–25 employee firms.

## Pricing guidance (US home services, 2026 norms)
- Exclusive lead, emergency (AC out / active leak / no power): **$40–$90 plumbing/HVAC, $30–$70 electrical**
- Exclusive, non-emergency quote request: **$20–$45**
- Shared lead (2–3 buyers): **$10–$25**
- Or monthly flat: **$500–$2,000/mo per service area** once volume is proven
- Start: first lead free or $1 trial week → then pay-per-lead. Raise price after close-rate proof. Get paid by card on file / Stripe link before releasing the 4th lead.

## Cold call script (60 seconds)
> Hi, is this [Name], owner at [Company]? I'm [Your Name] with HomeTrue Pros.
> We run a local site where homeowners in [City/ZIP] request AC/plumbing/electrical quotes — name, mobile, email, issue and urgency, all consented. We're getting requests in [Celina / Queen Creek / etc.] and looking for **one** licensed partner per trade per area so leads stay exclusive.
> Would it help if I sent you the first real one free — no card — so you can judge the quality? If it turns into a job, our standard exclusive rate is [$50], and you only pay for leads we send.
> What's the best mobile/email for me to send it to? … Great, I'll send [issue, ZIP, urgency] now and call you in 2 days to check it closed.

Objection handlers:
- *"We get enough from Google Ads"* → "Ads are $40+/click here and shared with 3 competitors. Ours is exclusive and pay-per-lead only when a homeowner actually asks."
- *"Send info by email"* → send Template A below, call back in 2 business days.
- *"Too expensive"* → offer shared-lead tier or first-lead-free; never lead with a discount.
- Gatekeeper → "Is [owner] in between jobs? I'll leave the one-free-lead offer by email — which address do they read?"

## Email A — intro (send after call / no answer)
Subject: Free exclusive [AC/plumbing] lead in [City] — today? (exclusive to one co.)

Hi [First name] team,

We run HomeTrue Pros, a local quote-request site for [City/ZIP area]. Homeowners submit service, issue, urgency, mobile + email (with consent to be contacted).

We're assigning **one exclusive partner per trade per area** in [City] so you never compete on our leads. I can send you a first lead free to judge quality — if it closes, standard pricing is pay-per-lead only (no monthly fee to start).

Interested? Reply "send it" and I'll forward the next [HVAC/plumbing/electrical] request with full details. Or grab 10 min: [booking link / your phone].

[Your name] · HomeTrue Pros · [phone] · [address]
You're receiving this because you run a licensed home-service business in [City]. Reply STOP to opt out.

## Email B — lead delivery (per lead)
Subject: New exclusive lead — [Service] · [City ZIP] · [Urgency]

Hi [Name],
New exclusive [HVAC/Plumbing/Electrical] lead:
• Issue: [AC not cooling] · Urgency: [Emergency — today]
• Customer: [Full name] · Mobile: [phone] · Email: [email] · ZIP: [zip]
• Details: [system/notes] · Submitted: [time] · Ref: [HTP-xxxx]
Please call within 15 minutes — speed wins these jobs. Reply CLOSED/NO ANSWER so we can credit only genuine bad numbers.
— [Your name], HomeTrue Pros

## Email C — 2-day follow-up / invoice nudge
Subject: Quick check — did the [City] lead turn into a job?
Hi [Name] — checking on lead [Ref] from [date]. Closed, quoted pending, or no answer? If it was a bad number we'll replace it free. Next lead in your area is ready when you are.
[Your name] · [phone]

## SMS to businesses (only if they've given their mobile / contacted you before — B2B texts still need consent)
Hi [Name], [YourName] @HomeTruePros — have an exclusive AC-repair request in [ZIP] (homeowner, mobile on file). Want it sent free as a trial? Reply Y/N.

## Consumer follow-up SMS/email (to form submitters — they consented)
Hi [Name], it's HomeTrue Pros — confirming your [AC repair] request in [City]. A licensed local pro will call [phone] shortly. Reply STOP to opt out.
Email: "Your request is in — here's what happens next" + what to do while waiting (photos of panel/water-heater label, breaker info) → increases their close rate and your renewal.

## Weekly routine
Mon: pitch 20 new companies (10 calls + 10 emails). Tue–Thu: deliver + follow up every lead <48h. Fri: send statements, collect payment, ask for referrals ("who's your best plumber friend in [next city]?"). Track in `leads.csv`: Ref, business sent to, price, closed?, paid?

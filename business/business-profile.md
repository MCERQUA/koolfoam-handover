# CLIENT.md — Business Profile
_This file is YOUR business configuration. Your AI assistant reads this to understand their specific business. Update it anytime._
_Populated 2026-07-09 from brand report + website + GMB. Fields marked "(confirm)" still need owner verification._

## Business Info
- **Company Name:** Kool Foam LLC
- **Trade/Industry:** Spray foam insulation + home performance
- **Service Area:** 90-mile radius of Enid, OK — covers North Central Oklahoma including OKC metro, Tulsa area, Stillwater, Ponca City, Woodward, and surrounding areas. Pipeline work travels up to 400 miles across OK, KS, TX, MO, AR _(confirm exact radius)_
- **Founded:** ~18 years in business (est. ~2008)
- **Website:** https://koolfoamllc.com
- **Phone:** (580) 574-9013 (main), (580) 264-2846 (secondary)
- **Address:** 8810 W Willow Rd, Enid, OK 73703
- **Google Business Profile:** 4.9★ (79 reviews)
- **LinkedIn:** https://www.linkedin.com/company/kool-foam-llc
- **Media:** Featured in Spray Foam Magazine for 150-mile Southern Hills Pipeline project

## Services Offered
- **Residential spray foam insulation** — open-cell and closed-cell _(confirm specific product lines/R-values)_
- **New construction spray foam** — dedicated page/service
- **Commercial spray foam insulation**
- **Pipeline insulation** — major service line since 2012; trench breakers and insulation pillows for pipeline contractors; travels up to 400 miles across OK/KS/TX/MO/AR
- **Insulation removal** _(confirmed from GMB review)_
- **Air sealing / air quality** — website references air filtration systems
- **Kool Home Performance** — sub-brand led by Casey (owner's son), focused on home performance/efficiency upgrades

## Pricing Model
- **Type:** (confirm — flat rate / time & materials / hybrid)
- **Average Job Size:** (confirm)
- **Minimum Service Call:** (confirm)
- **Claim:** Customers collectively save ~$500,000/month on energy bills (per website)

## Key Contacts
- **Owner:** Cory Boehs — 18 years insulating Oklahoma, still does field work
- **Suzanne:** "Chief Focus Officer" — keeps operations on track (likely Cory's spouse)
- **Office Manager / Admin:** Mary — phones, paperwork, GHL, FieldGroove
- **Sales & Site Visits:** Jesse — walks properties, does Plaud recordings
- **Casey:** Leading Kool Home Performance — Cory's son, "same standard"
- **Crew Leader:** Kadin — install crews
- **Additional Crew:** Johnny, Dillon, Caden (named in customer reviews)

## Company Values (per website)
- "Not satisfied. Thrilled." — they aim for the "oh my gosh" moment
- Three-party win on every job: customer, crew, company — if any loses, fix the system
- Generational standard: Cory's father spent 8 months fixing another contractor's failure without charging the customer. Own mistakes, fix them, make it right.
- Honest quoting: "We'll come look at it, give you an honest answer, and tell you whether we're the right fit — or not."

## Existing Systems & Workflows
- **Field Intelligence System:** Plaud (wearable voice recorder) → Zapier → Google Drive → Make.com → Claude AI
  - Sales reps (Jesse, Casey) record site visits on Plaud devices
  - Claude processes transcripts into: project notes, customer email drafts, sales call analysis
  - Mary receives 4 emails per visit: notification, project notes/quote checklist, customer email draft, call analysis
  - Mary manually updates GoHighLevel (CRM), FieldGroove (job management), CompanyCam (photos), and sends customer emails
  - Pipeline: GHL tracks contacts/tags → FieldGroove tracks jobs/tasks → CompanyCam for project photos
  - SOP owner: Mary (last updated April 2026, rev 2)
- **Proposed JamBot replacement:** Plaud → JamBot (direct webhook) → FieldGroove or GoHighLevel (see canvas: jambot-field-intelligence)

## Custom Agents
(Custom agent roles configured for their business)

## Brand Voice
- **Tone:** Warm, professional, not corporate — down-to-earth Oklahoma contractor
- **Personality:** Honest, family-run, takes pride in craft, doesn't oversell
- **Avoid:** Corporate jargon, pushy sales language, anything that doesn't sound like a straight-shooting tradesman
- **Key phrases from site:** "Come home to comfort", "a team that actually cares", "doing it right"

## Competitor Notes
(Key competitors — filled in by Competitor Intel agent. See the brand report for the initial SERP competitor set.)

## Website Health Notes
- Commercial page returns 404
- About page returns 404
- No schema markup or llms.txt
- Page speed issues (LCP 5.13s)
- No pricing transparency
- No warranty info published

## Notes
- **Brand health (report 2026-07-09):** score 64/100, grade C ("Developing — Present But Outranked"). **Local SEO is a standout at 99.3/100** (strong GMB: 4.9★, 79 reviews). ~154 referring domains. Main opportunity = organic ranking / content, where they're currently outranked.
- Full brand report: `.agents/brand-report-koolfoam.md` + canvas `brand-report-koolfoam.html`
- Full research profile: `.agents/koolfoam-full-profile.md`
- Pitch page for field intelligence replacement: canvas `jambot-field-intelligence`

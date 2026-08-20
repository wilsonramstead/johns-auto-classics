# John's Auto & Classics — demo site

Wave 59 (first Polk wave) · Tier 1 "Clean Slate" per DESIGN.md.

- **Business:** John's Auto & Classics (GBP "John's Auto & Classics LLC", LLC dropped)
- **Category:** auto repair & classic car service (Google primaryType `car_repair`)
- **Address:** 1230 Banana Rd, Lakeland, FL 33810 (Polk County — in territory)
- **Phone (GBP, used everywhere):** (863) 450-8503 → `tel:+18634508503`, `sms:+18634508503`
- **Rating shown:** 4.9 ★ / 106 Google reviews (≥4.4, so displayed)
- **Owner:** Johnny (referenced factually only — no owner-personality section, per the banned "Why Jim" pattern)
- **Live URL:** https://wilsoninnovations.net/johns-auto-classics/
- **Repo:** https://github.com/wilsonramstead/johns-auto-classics

## Design

- **Fonts (manifest-binding):** Spectral (display serif) + Albert Sans (body) — Google Fonts.
  No auto-repair sibling uses this pair.
- **Palette (manifest-binding):** warm cream + vintage racing green + **chrome silver** accent.
  `--green #1c5b41` / `--green-deep #124030` / `--green-ink #0b2519` / `--cream #f3ead9` /
  `--cream-2 #faf4e9` / `--paper #fdfbf7` / chrome gradient `#f4f7f7 → #dfe5e6 → #b9c3c5 → #e8edee`.
  Deliberately differentiated from `mcleods-auto-service` (cream/green/**gold**) by using a
  metallic chrome accent instead of gold, a lighter mid-tone racing green, and a different display face;
  and from the parallel wave-59 sibling `ripleys-automotive` (warm white / deep teal / amber).
- Chrome shows up structurally: eyebrow rules, service icon chips, and the hairline above the trust bar.

## Photos — 100% the business's own Google Business Profile photos

**No stock images are used on this site. Zero Unsplash IDs → no dedup collision surface.**
All 10 GBP photos were pulled via the Places API v1 photo-media endpoint, re-encoded with PIL,
every file ≤ 350 KB, and each one visually checked against its alt text.

| Asset | Source GBP photo | Attribution | Subject |
|---|---|---|---|
| `hero.jpg`, `og.jpg`, `cta.jpg` | gbp_06 | John Guerard | Red Chevrolet muscle car on the two-post lift, blue sky |
| `classics.jpg` | gbp_03 | John Guerard | Classic muscle car mid-build, front clip off, engine exposed |
| `divider.jpg` | gbp_05 | John Guerard | Shop bay and lift post (heavily overlaid) |
| `work-1.jpg` | gbp_04 | John Guerard | Black Ford Galaxie on the grass |
| `work-2.jpg` | gbp_07 | Billy Hutchinson | Patina air-cooled VW Beetle with roof rack |
| `work-3.jpg` | gbp_08 | Bob Marshall | Rebuilt front suspension close-up |
| `work-4.jpg` | gbp_09 | John Guerard | Cadillac Seville STS outside the service bays |
| `work-5.jpg` | gbp_01 | John Guerard | White BMW 3 Series |
| `work-6.jpg` | gbp_02 | John Guerard | Silver Cadillac Seville in the lot |

**Edits made:** `work-1.jpg` was cropped to remove a photographer's thumb intruding on the
top-right corner of the original frame. `hero.jpg` was cropped to trim empty foreground concrete.

**Excluded photo — painted/printed-number conflict:** GBP photo `gbp_00` is a picture of the shop's
business card. It prints **two** numbers — "Office 863-279-5194" and "Cell 863-450-8503" — plus the
email `johnsauto82@yahoo.com`. GBP lists only the cell, (863) 450-8503. Per the GBP-only rule the card
image was **not shipped**, and neither the office number nor the email appears anywhere on the site.
No other photo shows a painted or printed phone number.

**Stock-photo phash check:** N/A — no stock images were downloaded, so there is nothing to compare
against the UNKNOWN self-hosted image-ID folders (woods-fencing, da-costa-construction,
coastal-irrigation, out-fox-welding, marquez-pavers).

## Reviews

Five Google reviews, verbatim, attributed first name + last initial. No review card was fabricated.
Light normalization only:
- Billy H.: the business's own name corrected from "Jon's Auto" to "John's Auto"; a mid-sentence
  line break removed.
- Charles R.: shown as a **contiguous verbatim excerpt ending in an ellipsis** — the review continues
  with a long personal backstory that was left off, nothing was reworded.
- Curly quotes/apostrophes normalized.

Featured pull quote (divider band) is a contiguous verbatim excerpt from Charles R. The dark "accent"
tile in the reviews grid is a **rating summary, not a review** — it carries no quotation marks and no
personal attribution.

## Content sourcing — no invented facts

Every service claim traces to a review or a GBP photo:

- *Diagnostics & drivability, engine & mechanical, OEM parts* → Charles R. (idle issues, uncalibrated
  sensors, IAC valve replaced with an OEM AC Delco part, sensors recalibrated).
- *Classic & collector cars* → Bubba H. (a Chevelle), Billy H. (classic VW Beetle, car shows),
  business name, and the GBP photos.
- *Body, fiberglass & welding* → Jason C., quoted.
- *Brakes, steering & suspension* → GBP photo `gbp_08` (rebuilt front end).
- *Full vehicle go-throughs* → Bubba H. ("took the time to go over this car completely to make sure
  my dad was safe").

**Deliberately left out:** founding year, years in business, licenses/certifications, pricing,
warranties, towing, email address, the second (office) phone number, any service-area claim beyond
the GBP address, and the identity/year/model of any specific customer car beyond what is legible in
the photo itself. Named tech "Mitch" appears only inside Bubba H.'s verbatim review.

**Hours** are the exact GBP per-day hours (Mon/Wed/Fri 8:00 AM–5:30 PM, Tue/Thu 8:00 AM–4:00 PM,
closed Sat & Sun). Because Tue/Thu close 90 minutes earlier than the other weekdays, the hours card
carries a softening note: "Hours can vary depending on what's in the shop — it's always worth a quick
call before you head over."

## Build notes

- `noindex` + DEMO comment present; remove both when the site goes live.
- og:/twitter: tags use absolute URLs at `https://wilsoninnovations.net/johns-auto-classics/`,
  with `og:image` = the hero frame (DM link-preview bait).
- `AutoRepair` JSON-LD with full postal address, telephone, aggregateRating and the real
  per-day `openingHoursSpecification`.
- Mobile header standard: call CTA flush right at all widths, icon-only ≤600px, brand wraps and is
  never clipped. **No fixed bottom mobile call bar** (banned 8/3).
- Reveal system per DESIGN.md: `translateY(26px) scale(.975)` + `blur(7px)` → rest,
  `.8s cubic-bezier(.2,.7,.2,1)`, IntersectionObserver threshold 0 with `rootMargin` bottom +12%,
  staggered .1/.2/.3s delays, momentum-scroll safety sweep, all gated behind `prefers-reduced-motion`.
- Reviews use a CSS multi-column flow so the very different review lengths pack without ragged cards.
- "Website by Wilson Innovations" footer credit present.

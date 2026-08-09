# Mayfair Shine Co. — Implementation Plan

## Objective
Build a frontend-only luxury London cleaning landing page with a restrained palette of deep navy, warm white, electric cyan, brushed gold, and slate surfaces. The conversion action is a simulated, non-persistent booking flow repeated at natural decision points across the page.

## Design tokens
- `--background`: `#07111F` — deep navy page canvas and dark sections.
- `--foreground`: `#F5F2EA` — warm white primary text.
- `--surface`: `#101D2D` — cards, dialog panels, and elevated areas.
- `--surface-muted`: `#17283B` — secondary panels and form controls.
- `--primary`: `#52E6F2` — primary CTAs, active states, and focus rings.
- `--primary-foreground`: `#07111F` — text/icons on cyan actions.
- `--accent`: `#C9A66B` — premium accents, eyebrows, and dividers.
- `--accent-foreground`: `#07111F` — dark text on gold accents.
- `--muted-foreground`: `#AAB8C5` — supporting copy and metadata.
- `--border`: low-opacity warm-white/cyan lines.
- `--destructive`: `#EF6B73` — validation errors only.

Use semantic Tailwind aliases, controlled radii, editorial serif display typography, clean sans-serif UI text, limited cyan glow, and reduced-motion fallbacks.

## Page sections
1. Header with wordmark, anchor navigation, and booking CTA.
2. Hero with positioning, trust marker, and primary booking CTA.
3. Trust/data strip.
4. Services: Executive Flat, Luxury Residence, Penthouse Estate.
5. Why Mayfair Shine differentiators.
6. Pricing cards at estimated starting prices of £180, £320, and £550.
7. Founder spotlight with explicit placeholder portrait treatment.
8. Testimonials without inaccessible carousel behavior.
9. Accessible multi-open FAQ accordion.
10. Final CTA and footer with prototype legal/contact placeholders.

## CTA strategy
Use one shared booking action and place it in the header, hero, each service card, each pricing card, founder/trust context where useful, final CTA, and mobile sticky action. Every CTA opens the same booking experience.

## Booking MVP
- Client-side React state only; no persistence, backend, payment, calendar, CRM, or external transmission.
- Four steps: service/property details, date/time, contact/consent, review/confirmation.
- Consistent tier names and “bedrooms” terminology.
- Frontend estimate labeled as an estimate.
- Europe/London 24-hour minimum advance rule.
- UK postcode and phone validation; valid non-London postcodes receive a concierge-review note.
- Consent required before submission.
- Simulated 1.5-second submission, disabled controls, success state, and demo reference `MC-2026-XXXX`.
- Closing, Escape, backdrop dismissal, and success dismissal reset the flow.
- Focus management, keyboard support, visible labels, announcements, and reduced-motion behavior.

## Responsive behavior
Use a mobile-first layout, stacked cards, compact mobile navigation, a bottom-sheet-like booking surface on mobile, centered dialog on desktop, safe-area padding for the sticky CTA, and no gesture-only interactions.

## Files
- `app/page.tsx`: landing page, shared CTA wiring, booking state, estimate, validation, and success flow.
- `app/globals.css`: theme tokens, typography, layout helpers, focus states, and motion rules.
- `app/layout.tsx`: Mayfair Shine metadata and dark theme viewport.
- `IMPLEMENTATION _KICKS_MD.md`: this implementation record.

## Verification
Run lint and production build. Verify every CTA, modal reset path, validation, estimate updates, date rule, loading, success reference, keyboard flow, reduced motion, mobile sticky CTA, responsive layout, and token contrast. Confirm no user data is persisted or transmitted.

## Risks
The page is a polished demonstration MVP rather than a production booking system. Claims, testimonials, legal links, founder imagery, and service metrics are prototype content and require production verification before launch. Timezone validation must remain safe across browser timezones and UK daylight-saving changes.

## Implementation order
1. Apply semantic tokens and metadata.
2. Build responsive page sections.
3. Wire repeated CTAs and mobile sticky action.
4. Implement booking flow and estimate logic.
5. Add accessibility and reduced-motion behavior.
6. Run lint/build and browser verification.
7. Review final visual hierarchy and CTA density.

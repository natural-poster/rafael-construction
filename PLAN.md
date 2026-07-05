# Rafael Construction & Remodeling — Website Strategy & Build Plan

> Placeholder brand: **RAFAEL CONSTRUCTION & REMODELING** — swap name/logo/phone/city anytime.
> Market: USA (English). Goal: a national-level, lead-generating, SEO-ready site.

---

## 1. Strategic Goal
Turn cold visitors into booked estimates. Every section answers one of three buyer questions:
**"Can I trust them?" → "Can they do MY project?" → "How do I start?"**
The whole page funnels toward one action: **Request a Free Estimate** (form) or **Call**.

## 2. Positioning & Emotional Story (the "why him")
People don't buy remodeling — they buy the *feeling of finally loving where they live*.
The copy is built on a narrative arc:
1. **The ache** — "the kitchen you apologize for, the bathroom you avoid."
2. **The guide** — Rafael, a craftsman who treats your home like his own.
3. **The transformation** — before → after, calm process, no surprises.
4. **The call** — start with a free, no-pressure estimate.

## 3. Conversion Architecture (research-backed)
- Value proposition understood in **under 5 seconds** above the fold.
- **Sticky click-to-call** + mobile call bar (65%+ traffic is mobile).
- CTA repeated at every scroll depth (hero, mid, band, footer).
- **Trust signals**: licensed/bonded/insured, reviews, before/after, warranty, project count.
- Short, friendly lead form (name, phone, email, project type, message).
- Fast load, no heavy frameworks — inline CSS/JS, lazy images.

## 4. SEO Foundation (Local SEO)
- Semantic HTML5, one `<h1>`, descriptive headings.
- **JSON-LD structured data**: `LocalBusiness` (name, address, geo, hours, phone, rating) + `FAQPage`.
- Meta title/description + Open Graph + Twitter cards.
- Service-area section (targets "remodeling near me" + city terms).
- FAQ section = long-tail keyword capture + rich results.
- Speed + mobile-first = Core Web Vitals friendly.
- **Off-site (owner tasks):** Google Business Profile, reviews velocity (2+/mo), local citations.

## 5. Page Sections (in order)
1. Top utility bar — address + hours + phone (click-to-call)
2. Sticky header — logo, nav, "Free Estimate" CTA
3. **Hero** — emotional headline, sub, dual CTA, animated stat counters, background photo
4. Trust strip — Licensed • Bonded • Insured • Financing
5. **Story / About Rafael** — emotional narrative + portrait
6. **Services** — 6 rich cards (Bathroom, Kitchen, Whole-Home, Additions, Roofing/Exterior, Custom/Luxury)
7. **Process timeline** — 4 steps (Consult → Design & Quote → Build → Walkthrough)
8. **Before / After** — interactive drag slider
9. **Portfolio** — filterable project gallery
10. **Why Rafael** — differentiators (personal service, transparency, craftsmanship, warranty)
11. **Testimonials** — review cards with stars
12. **Service Areas** — city grid
13. **FAQ** — accordion (SEO + objection handling)
14. **Lead CTA + Form** — the conversion moment
15. Footer — sitemap, contact, social, schema

## 6. Design System
- **Type:** Space Grotesk (display/architectural) + Inter (body).
- **Palette:** charcoal ink `#14181f`, warm amber/gold `#f2a63b`, cream `#f7f4ee`, white.
- **Feel:** premium, architectural, warm-but-solid. Generous whitespace, big imagery.
- **Motion:** scroll-reveal (IntersectionObserver), animated counters, parallax hero,
  smooth hover lifts, accordion + before/after interactions. All subtle, no jank.
- **Icons:** consistent inline SVG line-icon set (no external icon font).

## 7. Tech
- Single self-contained `index.html` (inline CSS + vanilla JS). Zero dependencies.
- Fully responsive, RTL-safe structure, accessible (aria labels, keyboard).
- Images: Unsplash (placeholder) — replace with Rafael's real before/after shots.

## 8. Handoff / Go-Live Checklist
- [ ] Replace brand name, logo, phone, email, address, city list
- [ ] Swap stock photos → real project photos (before/after)
- [ ] Connect form to email/CRM (Formspree/Netlify/API endpoint)
- [ ] Add real Google reviews + embed map
- [ ] Set up Google Business Profile + Analytics + Search Console
- [ ] Buy domain + SSL + deploy (Netlify/Vercel/host)

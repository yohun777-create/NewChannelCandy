# CANDY Website Strategy

## Concise Implementation Plan

1. Build the homepage as a modular, mobile-first static site with semantic HTML, reusable CSS primitives, and lightweight progressive enhancement.
2. Position CANDY as a premium culture platform by separating media, event IP, and space infrastructure into clear narrative blocks.
3. Use bold display typography, restrained color, performance imagery, and minimal motion to avoid generic startup or agency patterns.

## Full Sitemap

- Home
- About CANDY
- Media
  - Editorial Features
  - Performance Content
  - Dispatch / Journal
- Candy Live
  - Overview
  - Upcoming Editions
  - Archive
  - Brand / Sponsor Opportunities
- Candy Seongsu
  - Space Overview
  - Programming
  - Rental / Collaboration Inquiry
- Partnerships
  - Brand Collaborations
  - Media Partnerships
  - Venue / Institutional Partnerships
- Journal / News
- Contact

## Homepage Structure

### 1. Hero

- Purpose: Establish CANDY as a media-driven cultural platform with immediate authority.
- CTA: Explore Candy Live / Partner with CANDY

### 2. Brand Statement

- Purpose: Clarify the business model and differentiate CANDY from a studio, agency, or portfolio.
- CTA: Implicit narrative CTA that leads users into content and IP sections.

### 3. Featured Media / Content

- Purpose: Show that audience growth starts with editorial and culture-native publishing.
- CTA: Discuss content partnership

### 4. Featured Event IP

- Purpose: Position Candy Live as the commercial and cultural flagship.
- CTA: Request Candy Live deck

### 5. Cultural Space Section

- Purpose: Position Candy Seongsu as long-term infrastructure, not a side venue.
- CTA: Inquire about space programming

### 6. Credibility / Proof

- Purpose: Give business-facing visitors a quick logic for trust, scalability, and partner fit.
- CTA: Soft proof-driven CTA that supports the partnership inquiry below.

### 7. Partnership CTA

- Purpose: Convert brand, venue, and media interest into direct B2B outreach.
- CTA: Start a partnership inquiry

### 8. Footer

- Purpose: Reinforce brand position and provide persistent contact/navigation.
- CTA: General contact

## Reusable Components

- Sticky header with mobile toggle
- Section heading block
- Eyebrow label
- Primary / secondary buttons
- Floating image overlay card
- Principle card
- Media card
- Proof card
- Chip list
- Signal strip
- Detail list
- Partnership panel
- Footer link cluster

## Design System Primitives

- Colors
  - Background: warm bone
  - Surface: soft parchment
  - Ink: near-black
  - Accent: oxidized ember
- Type
  - Display: bold geometric grotesk
  - Editorial accent: serif italic
  - Body: clean Korean-friendly sans
- Layout
  - Framed section rhythm
  - Asymmetric image/text grids
  - Rounded brutal cards with thin rules
- Motion
  - Single reveal-on-scroll pattern
  - Minimal button lift
- Accessibility
  - Skip link
  - Semantic landmarks
  - Keyboard-visible focus states
  - Reduced-motion support

## Current Code Limitations

- The homepage is implemented as a static prototype, so CMS integration, dynamic event feeds, and live content management are not wired yet.
- Images are local placeholders, which means the visual system is correct but the brand assets are not yet proprietary or optimized for web delivery.
- The navigation structure is prepared, but only the homepage is implemented, so deeper pages in the sitemap are still conceptual.
- CTA flows currently rely on `mailto:` links rather than a full inquiry form, CRM integration, or analytics-aware funnel.
- Typography depends on hosted web fonts, so final production should define fallback loading and performance budgets more explicitly.

## Improvement Ideas

- Add a CMS-backed journal and event archive so media and IP can scale without hard-coded content.
- Replace placeholder imagery with commissioned performance photography and a controlled motion reel.
- Introduce a dedicated partnership funnel with inquiry segmentation for brand, venue, and media leads.
- Build individual pages for Candy Live and Candy Seongsu with schedules, archives, and operational proof.
- Add analytics events for CTA clicks, scroll depth, and section engagement to validate conversion assumptions.
- Refine the responsive art direction with device-specific image crops and lazy loading.

# Hạ Long Discovery Website — Design Spec

Date: 2026-07-19
Status: Approved by user, ready for implementation planning

## Context

Full brief already exists in `claude.md` (project root) — editorial/magazine-luxury
tourism site for Vịnh Hạ Long, inspired by meech213.com (see
`www.meech213.com_.png`). That file is the primary source of truth for design
tokens (colors, fonts, spacing rules), section content, responsive rules, and
SEO/performance requirements. This spec captures the decisions made during
brainstorming that `claude.md` leaves open, plus the concrete build/QA plan.

## Decisions

### 1. Site structure
Single-page site: `index.html`, `index.css`, `index.js` at project root, vanilla
stack (no framework, no build step), per `claude.md`. All 10 sections (Hero,
About, Gallery, Cruise & Tours, Experiences, Cuisine, Services, Blog, Contact,
Footer) live on one scrollable page as anchor targets.

### 2. Hero composition (mapped from reference image)
Reference (`www.meech213.com_.png`) shows: 3 large photo cards, rotated and
overlapping, cream background; handwriting-font tagline top-left; social links
top-right; centered magazine-cover-style image with logo overlay; big wordmark
lower-center; scattered nav strip along the bottom edge.

Adaptation for Hạ Long:
- Center "cover" card: Vịnh Hạ Long panorama (plays the role of the Grazia
  cover), with the site wordmark treated similarly to the "MEECH" logo overlay.
- Left card: cave photo (e.g. Hang Sửng Sốt), rotated opposite direction.
- Right card: cruise/boat photo, rotated same direction as reference's right
  card.
- Tagline top-left in Dancing Script: "Di sản thiên nhiên thế giới".
- Social icons top-right: Email, Facebook, Instagram, YouTube (per claude.md).
- Big wordmark "HẠ LONG DISCOVERY" centered lower-hero, Playfair Display,
  clamp(4rem, 8vw, 8rem).
- Scattered nav strip pinned to bottom, same loose asymmetric spacing as
  reference (items are not evenly spaced/aligned).

### 3. Navigation scope
Main scattered nav = 6 items only, to preserve the sparse/artistic density of
the reference: Trang chủ · Về Hạ Long · Cảnh đẹp · Du thuyền · Dịch vụ · Liên
hệ. Experiences/Cuisine/Blog are reached by scrolling or via footer links —
they are NOT added to the scattered nav (10 items would be visually denser
than the reference and defeat the "editorial whitespace" look).

Mobile: fullscreen overlay menu triggered by hamburger, listing all 6 primary
nav items (not all 10 sections) stacked, consistent with desktop nav scope.

### 4. Image sourcing
No image-generation tool is available in this environment. Use real, freely
licensed stock photography (Unsplash/Pexels) of Vịnh Hạ Long / Quảng Ninh
subjects, hotlinked via pinned direct image URLs (not the random-source API,
which is unreliable) — one specific URL chosen per image slot so the layout
is stable across reloads. Subjects needed: bay panorama, limestone karsts,
cave interior, cruise boat exterior/deck, kayak, floating fishing village,
seafood dishes, sunset over the bay, Ti Tốp island beach.

### 5. Build & visual-QA workflow
1. Build HTML structure + design tokens (CSS variables) first.
2. Build Hero section fully (markup + CSS + rotation/positioning).
3. Screenshot the hero via headless Chrome
   (`chrome.exe --headless --disable-gpu --screenshot --window-size=...`)
   at a viewport comparable to the reference image and visually diff against
   `www.meech213.com_.png` (side-by-side read via the Read tool). Iterate on
   spacing/rotation/typography until it reads as the same composition family.
4. Build remaining sections in order per `claude.md` (About → Gallery →
   Cruise & Tours → Experiences → Cuisine → Services → Blog → Contact →
   Footer), each with its specified scroll-animation treatment.
5. Add Intersection-Observer-driven scroll animations globally (fade-up,
   fade-left/right, scale-in, stagger) per the "MỌI SECTION" rule in
   claude.md.
6. Responsive pass across the four breakpoints in claude.md (mobile-first),
   verified via headless-Chrome screenshots at mobile/tablet/desktop widths.
7. SEO/perf pass: meta tags, alt text, semantic headings, lazy-loading,
   Schema.org TouristDestination structured data.

No git repository exists in this directory; this spec and subsequent work are
tracked as plain files rather than commits unless the user asks to initialize
one.

## Out of scope
- CMS/backend, contact form submission handling (form is presented but not
  wired to a backend — no server available).
- Multi-language toggle (Vietnamese only, per claude.md's "ngôn ngữ chính").
- Automated cross-browser testing beyond Chrome/Edge headless screenshots.

# Hạ Long Discovery Website Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a complete, single-page, editorial-luxury tourism website for Vịnh Hạ Long (`index.html` / `index.css` / `index.js`, vanilla stack, no build tools), matching the composition of `www.meech213.com_.png` and the full spec in `claude.md`.

**Architecture:** One HTML document with 10 anchored `<section>`s inside `<main>`, one global stylesheet using CSS custom properties as design tokens, one global script exposing a small reusable engine (scroll-reveal via IntersectionObserver, counters, mobile nav) that every section wires into via `data-*` attributes. Images are hotlinked from pre-verified Unsplash/Pexels CDN URLs (no image-generation tool available). No backend — the contact form is presented but not wired to a server.

**Tech Stack:** HTML5, vanilla CSS3 (Grid/Flexbox/clamp/clip-path), vanilla JS (IntersectionObserver), Google Fonts (Playfair Display, Be Vietnam Pro, Inter, Dancing Script). No frameworks, no npm dependencies for the site itself. Node/Chrome/Edge (already confirmed present on this machine) are used only as **build-time tooling** for headless-screenshot visual QA, not shipped to the site.

## Global Constraints

- Design tokens (exact hex, from `claude.md`): bg primary `#FAF8F5`, bg secondary `#F0EDE8`, text primary `#1A1A1A`, text muted `#8A8A8A`, accent teal `#0E7C6B`, accent gold `#D4A853`, accent blue `#1B4D6E`.
- Fonts (exact stack, from `claude.md`): heading = Playfair Display; body = Be Vietnam Pro (Vietnamese-friendly) with Inter fallback; accent/tagline = Dancing Script. Load via the exact Google Fonts URL specified in `claude.md`.
- Animation: every section must have a scroll animation (IntersectionObserver, not a library). Duration 0.6–1s, easing `cubic-bezier(0.25, 0.46, 0.45, 0.94)`, trigger threshold 0.15–0.3, animate once only.
- Mobile-first responsive, breakpoints from `claude.md`: <375px, <768px, 768–1199px, 1200px+. No horizontal scroll. Body text ≥16px. Form inputs ≥16px font-size (iOS zoom guard). Touch targets ≥48×48px.
- Hotline `0829 77 9999` must render as a real `tel:+84829779999` link, prominent in header/contact, plus a sticky mobile "Gọi ngay" bar.
- Company: Helios Company Ltd — Bất động sản · Du lịch · Nghỉ dưỡng, 15 năm kinh nghiệm — must appear in About and Contact/Footer.
- No placeholder images — use only the pre-verified real photo URLs listed in Task 4's image table (sourced below). Every `<img>` has real, descriptive Vietnamese `alt` text.
- Exactly one `<h1>` on the page (in Hero). Semantic HTML5 landmarks (`header`, `nav`, `main`, `section`, `footer`).
- Single language: Vietnamese only.

### Verified image URLs (use exactly these — do not substitute or invent new ones)

| # | Use | Direct URL | Alt text (vi) |
|---|-----|-----------|----------------|
| 1 | Hero center panorama | `https://images.pexels.com/photos/30667596/pexels-photo-30667596.jpeg?cs=srgb&dl=pexels-karolina-2031292-30667596.jpg&fm=jpg` | Toàn cảnh Vịnh Hạ Long với hàng nghìn đảo đá vôi và thuyền đánh cá |
| 2 | Hero left (cave) | `https://images.pexels.com/photos/14776271/pexels-photo-14776271.jpeg?cs=srgb&dl=pexels-quang-nguyen-vinh-222549-14776271.jpg&fm=jpg` | Nhũ đá lung linh trong lòng hang động Hạ Long |
| 3 | Hero right (cruise) | `https://images.pexels.com/photos/37042739/pexels-photo-37042739.jpeg?cs=srgb&dl=pexels-jenny-tran-2155428053-37042739.jpg&fm=jpg` | Du thuyền lướt qua những đảo đá vôi trên Vịnh Hạ Long |
| 4 | About section | `https://images.pexels.com/photos/35859002/pexels-photo-35859002.png?cs=srgb&dl=pexels-anh-nguyen-517648218-35859002.jpg&fm=jpg` | Đảo đá vôi ẩn hiện trong sương sớm trên Vịnh Hạ Long |
| 5 | Gallery — Hang Sửng Sốt | `https://images.unsplash.com/photo-1646477250096-ed46b5da2052?fm=jpg&q=60&w=3000&auto=format&fit=crop&ixlib=rb-4.1.0` | Du khách khám phá lòng hang Sửng Sốt |
| 6 | Gallery — Đảo Ti Tốp | `https://images.unsplash.com/photo-1669819894338-53ab7afc6958?fm=jpg&q=60&w=3000&auto=format&fit=crop&ixlib=rb-4.1.0` | Bãi biển yên bình tại đảo Ti Tốp |
| 7 | Gallery — Hang Đầu Gỗ | `https://images.pexels.com/photos/36907622/pexels-photo-36907622.jpeg?cs=srgb&dl=pexels-open-borders-36907622.jpg&fm=jpg` | Bậc đá dẫn vào cửa hang Đầu Gỗ |
| 8 | Gallery — Hòn Gà Chọi | `https://images.pexels.com/photos/692426/pexels-photo-692426.jpeg?cs=srgb&dl=pexels-scott-vinnicombe-photo-692426.jpg&fm=jpg` | Trụ đá vôi sừng sững giữa mặt nước tại Quảng Ninh |
| 9 | Gallery — Bãi Cháy | `https://images.pexels.com/photos/33457514/pexels-photo-33457514.jpeg?cs=srgb&dl=pexels-nguyendesigner-33457514.jpg&fm=jpg` | Toàn cảnh khu vực ven biển Bãi Cháy |
| 10 | Cruise — daytime | `https://images.pexels.com/photos/31387030/pexels-photo-31387030.jpeg?cs=srgb&dl=pexels-zsuzsa-zsuzsa-127738300-31387030.jpg&fm=jpg` | Du thuyền cao cấp giữa vịnh nước xanh ngọc |
| 11 | Cruise — sunset | `https://images.unsplash.com/photo-1668000018482-a02acf02b22a?fm=jpg&q=60&w=3000&auto=format&fit=crop&ixlib=rb-4.1.0` | Du thuyền lúc hoàng hôn trên Vịnh Hạ Long |
| 12 | Experiences — kayak | `https://images.unsplash.com/photo-1697850084120-4896a446a04d?fm=jpg&q=60&w=3000&auto=format&fit=crop&ixlib=rb-4.1.0` | Du khách chèo kayak xuyên hang động |
| 13 | Experiences — làng chài | `https://images.unsplash.com/photo-1759853700845-10edf8eef6a8?fm=jpg&q=60&w=3000&auto=format&fit=crop&ixlib=rb-4.1.0` | Làng chài nổi giữa những đảo đá vôi |
| 14 | Cuisine — chả mực | `https://images.unsplash.com/photo-1565878026031-b79b3c9baf01?fm=jpg&q=60&w=3000&auto=format&fit=crop&ixlib=rb-4.1.0` | Chả mực nướng thơm lừng đặc sản Hạ Long |
| 15 | Cuisine — hải sản | `https://plus.unsplash.com/premium_photo-1753126769826-e6b78dac47c3?fm=jpg&q=60&w=3000&auto=format&fit=crop&ixlib=rb-4.1.0` | Bàn tiệc hải sản tươi ngon vùng biển |
| 16 | Services — resort | `https://images.unsplash.com/photo-1718942899965-4fc10607d805?fm=jpg&q=60&w=3000&auto=format&fit=crop&ixlib=rb-4.1.0` | Phòng nghỉ resort cao cấp hướng biển |
| 17 | Blog 1 | `https://images.pexels.com/photos/36762633/pexels-photo-36762633.jpeg?cs=srgb&dl=pexels-alex-vo-2157406627-36762633.jpg&fm=jpg` | Đảo đá vôi và làn nước ngọc bích tại Vịnh Hạ Long |
| 18 | Blog 2 | `https://images.pexels.com/photos/28356817/pexels-photo-28356817.jpeg?cs=srgb&dl=pexels-flaval-28356817.jpg&fm=jpg` | Quần đảo đá vôi nổi bật dưới nắng tại Hạ Long |
| 19 | Blog 3 | `https://images.unsplash.com/photo-1663602020492-ee3aea145f2b?fm=jpg&q=60&w=3000&auto=format&fit=crop&ixlib=rb-4.1.0` | Nhìn từ hang Sửng Sốt xuống toàn cảnh Vịnh Hạ Long |

---

### Screenshot tooling (used across multiple tasks)

Windows Chrome is at `C:\Program Files\Google\Chrome\Application\chrome.exe`. From Bash (Git Bash), take a screenshot with:

```bash
"/c/Program Files/Google/Chrome/Application/chrome.exe" \
  --headless --disable-gpu --hide-scrollbars \
  --screenshot="/c/Users/ntkhu/OneDrive/Desktop/Website test/qa/hero.png" \
  --window-size=1400,1000 \
  "file:///C:/Users/ntkhu/OneDrive/Desktop/Website%20test/index.html"
```

Dump the post-load DOM (to grep for JS-applied classes) with:

```bash
"/c/Program Files/Google/Chrome/Application/chrome.exe" \
  --headless --disable-gpu --dump-dom --virtual-time-budget=3000 \
  "file:///C:/Users/ntkhu/OneDrive/Desktop/Website%20test/index.html" \
  > "/c/Users/ntkhu/OneDrive/Desktop/Website test/qa/dom.html"
```

Create the `qa/` output directory once, in Task 1.

---

### Task 1: Git init, folder scaffold, HTML shell, design tokens

**Files:**
- Create: `.gitignore`
- Create: `qa/.gitkeep`
- Create: `index.html`
- Create: `index.css`
- Create: `index.js`

**Interfaces:**
- Produces: CSS custom properties `--color-bg-primary`, `--color-bg-secondary`, `--color-text-primary`, `--color-text-muted`, `--color-accent-teal`, `--color-accent-gold`, `--color-accent-blue`, `--font-heading`, `--font-body`, `--font-accent`, `--ease-out-soft`, `--duration-base`, `--container-max`, `--space-section`, `--space-gutter`; utility classes `.container`, `.section`. HTML skeleton with empty-but-present `<header id="site-header">`, `<main>` containing `<section id="hero">` `<section id="about">` `<section id="gallery">` `<section id="cruise">` `<section id="experiences">` `<section id="cuisine">` `<section id="services">` `<section id="blog">` `<section id="contact">`, and `<footer id="site-footer">`.

- [ ] **Step 1: Initialize git**

```bash
cd "/c/Users/ntkhu/OneDrive/Desktop/Website test"
git init
```

- [ ] **Step 2: Create `.gitignore`**

```
qa/*.png
qa/*.html
!qa/.gitkeep
```

- [ ] **Step 3: Create the `qa/` output folder**

```bash
mkdir -p "/c/Users/ntkhu/OneDrive/Desktop/Website test/qa"
touch "/c/Users/ntkhu/OneDrive/Desktop/Website test/qa/.gitkeep"
```

- [ ] **Step 4: Write `index.html`**

```html
<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Hạ Long Discovery — Khám phá Vịnh Hạ Long, Quảng Ninh</title>
<meta name="description" content="Khám phá vẻ đẹp kỳ vĩ của Vịnh Hạ Long — Di sản Thiên nhiên Thế giới UNESCO. Du thuyền, hang động, ẩm thực và nghỉ dưỡng cao cấp cùng Helios Company Ltd. Hotline 0829 77 9999.">
<meta name="keywords" content="Vịnh Hạ Long, du lịch Hạ Long, Quảng Ninh, UNESCO, du thuyền Hạ Long, hang động Hạ Long">
<meta property="og:title" content="Hạ Long Discovery — Khám phá Vịnh Hạ Long">
<meta property="og:description" content="Di sản Thiên nhiên Thế giới UNESCO — trải nghiệm du lịch cao cấp cùng Helios Company Ltd.">
<meta property="og:type" content="website">
<meta property="og:image" content="https://images.pexels.com/photos/30667596/pexels-photo-30667596.jpeg?cs=srgb&dl=pexels-karolina-2031292-30667596.jpg&fm=jpg">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;0,900;1,400&family=Inter:wght@300;400;500;600&family=Dancing+Script:wght@400;700&family=Be+Vietnam+Pro:wght@300;400;500;600&display=swap" rel="stylesheet">
<link rel="stylesheet" href="index.css">
</head>
<body>
<a class="skip-link" href="#main">Bỏ qua đến nội dung chính</a>

<header id="site-header"></header>

<main id="main">
  <section id="hero" class="section"></section>
  <section id="about" class="section"></section>
  <section id="gallery" class="section"></section>
  <section id="cruise" class="section"></section>
  <section id="experiences" class="section"></section>
  <section id="cuisine" class="section"></section>
  <section id="services" class="section"></section>
  <section id="blog" class="section"></section>
  <section id="contact" class="section"></section>
</main>

<footer id="site-footer"></footer>

<script src="index.js" defer></script>
</body>
</html>
```

- [ ] **Step 5: Write `index.css` (reset + design tokens + base typography)**

```css
:root {
  --color-bg-primary: #FAF8F5;
  --color-bg-secondary: #F0EDE8;
  --color-text-primary: #1A1A1A;
  --color-text-muted: #8A8A8A;
  --color-accent-teal: #0E7C6B;
  --color-accent-gold: #D4A853;
  --color-accent-blue: #1B4D6E;

  --font-heading: 'Playfair Display', serif;
  --font-body: 'Be Vietnam Pro', 'Inter', sans-serif;
  --font-accent: 'Dancing Script', cursive;

  --ease-out-soft: cubic-bezier(0.25, 0.46, 0.45, 0.94);
  --duration-base: 0.8s;

  --container-max: 1400px;
  --space-section: clamp(4rem, 8vw, 8rem);
  --space-gutter: clamp(1.5rem, 5vw, 4rem);
}

*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

html { scroll-behavior: smooth; }

body {
  background: var(--color-bg-primary);
  color: var(--color-text-primary);
  font-family: var(--font-body);
  font-size: 16px;
  line-height: 1.6;
  overflow-x: hidden;
}

h1, h2, h3, h4 { font-family: var(--font-heading); font-weight: 700; line-height: 1.1; }

img { max-width: 100%; display: block; }

a { color: inherit; text-decoration: none; }

button { font-family: inherit; cursor: pointer; border: none; background: none; }

.container { max-width: var(--container-max); margin: 0 auto; padding: 0 var(--space-gutter); }

.section { padding: var(--space-section) 0; position: relative; }

.skip-link {
  position: absolute; left: -999px; top: 0; z-index: 100;
  background: var(--color-accent-teal); color: #fff; padding: 0.75rem 1.5rem;
}
.skip-link:focus { left: 0; }
```

- [ ] **Step 6: Create empty `index.js` with a `DOMContentLoaded` stub**

```js
document.addEventListener('DOMContentLoaded', () => {
  // Section-specific and global init calls are added in later tasks.
});
```

- [ ] **Step 7: Verify the shell loads without console errors**

```bash
"/c/Program Files/Google/Chrome/Application/chrome.exe" \
  --headless --disable-gpu --dump-dom --virtual-time-budget=2000 \
  "file:///C:/Users/ntkhu/OneDrive/Desktop/Website%20test/index.html" \
  > "/c/Users/ntkhu/OneDrive/Desktop/Website test/qa/dom.html"
```

Expected: command exits 0 and `qa/dom.html` contains `<section id="hero" class="section">`.

- [ ] **Step 8: Commit**

```bash
git add .gitignore qa/.gitkeep index.html index.css index.js
git commit -m "chore: scaffold Ha Long Discovery site shell and design tokens"
```

---

### Task 2: Scroll-animation & interaction engine

**Files:**
- Modify: `index.js`
- Modify: `index.css`

**Interfaces:**
- Consumes: nothing beyond the DOM shell from Task 1.
- Produces: JS functions `initScrollAnimations()`, `initCounters()`, `initMobileNav()`, called from the `DOMContentLoaded` listener. CSS attribute-selectors `[data-animate="fade-up"]`, `[data-animate="fade-left"]`, `[data-animate="fade-right"]`, `[data-animate="scale-in"]` (initial hidden state) and `.is-visible` (revealed state); utility classes `.stagger-1` through `.stagger-6` (transition-delay 0.1s increments). All later section tasks attach `data-animate="…"` (+ optional `.stagger-N`) to elements to opt into scroll reveal, and `data-counter="<number>"` to opt into count-up.

- [ ] **Step 1: Add animation CSS to `index.css`**

```css
[data-animate] {
  opacity: 0;
  transition: opacity var(--duration-base) var(--ease-out-soft),
              transform var(--duration-base) var(--ease-out-soft);
}
[data-animate="fade-up"] { transform: translateY(40px); }
[data-animate="fade-left"] { transform: translateX(-40px); }
[data-animate="fade-right"] { transform: translateX(40px); }
[data-animate="scale-in"] { transform: scale(0.8); }
[data-animate].is-visible { opacity: 1; transform: none; }

.stagger-1 { transition-delay: 0.1s; }
.stagger-2 { transition-delay: 0.2s; }
.stagger-3 { transition-delay: 0.3s; }
.stagger-4 { transition-delay: 0.4s; }
.stagger-5 { transition-delay: 0.5s; }
.stagger-6 { transition-delay: 0.6s; }

@media (prefers-reduced-motion: reduce) {
  [data-animate] { opacity: 1; transform: none; transition: none; }
}
```

- [ ] **Step 2: Replace `index.js` with the interaction engine**

```js
function initScrollAnimations() {
  const targets = document.querySelectorAll('[data-animate]');
  const observer = new IntersectionObserver((entries) => {
    entries.forEach((entry) => {
      if (entry.isIntersecting) {
        entry.target.classList.add('is-visible');
        observer.unobserve(entry.target);
      }
    });
  }, { threshold: 0.2 });
  targets.forEach((el) => observer.observe(el));
}

function initCounters() {
  const counters = document.querySelectorAll('[data-counter]');
  const observer = new IntersectionObserver((entries) => {
    entries.forEach((entry) => {
      if (!entry.isIntersecting) return;
      const el = entry.target;
      const target = parseInt(el.dataset.counter, 10);
      const duration = 1500;
      const start = performance.now();
      function tick(now) {
        const progress = Math.min((now - start) / duration, 1);
        el.textContent = Math.floor(progress * target).toLocaleString('vi-VN');
        if (progress < 1) {
          requestAnimationFrame(tick);
        } else {
          el.textContent = target.toLocaleString('vi-VN');
        }
      }
      requestAnimationFrame(tick);
      observer.unobserve(el);
    });
  }, { threshold: 0.5 });
  counters.forEach((el) => observer.observe(el));
}

function initMobileNav() {
  const toggle = document.getElementById('nav-toggle');
  const overlay = document.getElementById('nav-overlay');
  if (!toggle || !overlay) return;
  toggle.addEventListener('click', () => {
    const isOpen = overlay.classList.toggle('is-open');
    toggle.setAttribute('aria-expanded', String(isOpen));
    document.body.style.overflow = isOpen ? 'hidden' : '';
  });
  overlay.querySelectorAll('a').forEach((link) => {
    link.addEventListener('click', () => {
      overlay.classList.remove('is-open');
      toggle.setAttribute('aria-expanded', 'false');
      document.body.style.overflow = '';
    });
  });
}

document.addEventListener('DOMContentLoaded', () => {
  initScrollAnimations();
  initCounters();
  initMobileNav();
});
```

- [ ] **Step 3: Add one temporary probe element to verify the engine fires, then remove it**

Temporarily add `<h2 data-animate="fade-up">probe</h2>` inside `#hero` in `index.html`, save, then run:

```bash
"/c/Program Files/Google/Chrome/Application/chrome.exe" \
  --headless --disable-gpu --dump-dom --virtual-time-budget=3000 \
  "file:///C:/Users/ntkhu/OneDrive/Desktop/Website%20test/index.html" \
  > "/c/Users/ntkhu/OneDrive/Desktop/Website test/qa/dom.html"
```

Expected: `qa/dom.html` contains `data-animate="fade-up" class="is-visible"` (hero is above the fold at load, so IntersectionObserver fires immediately). Then remove the probe `<h2>` from `index.html` — the real hero content is built in Task 4.

- [ ] **Step 4: Commit**

```bash
git add index.js index.css
git commit -m "feat: add IntersectionObserver scroll-reveal, counter, and mobile-nav engine"
```

---

### Task 3: Header, scattered navigation, mobile overlay menu, sticky call bar

**Files:**
- Modify: `index.html`
- Modify: `index.css`
- Modify: `index.js` (none — reuses `initMobileNav` from Task 2)

**Interfaces:**
- Consumes: `initMobileNav()` (Task 2), section IDs `#hero #about #gallery #cruise #services #contact` (Task 1).
- Produces: `#nav-toggle` button, `#nav-overlay` fullscreen menu (both required by `initMobileNav`), `.mobile-cta-bar` fixed call button (used by no other task, but must remain outside `<header>` so it can be `position: fixed` independent of header scroll behavior).

- [ ] **Step 1: Fill `<header id="site-header">` in `index.html`**

```html
<header id="site-header">
  <div class="header-social">
    <a href="mailto:contact@heliosco.vn">EMAIL</a>
    <a href="https://facebook.com" target="_blank" rel="noopener">FACEBOOK</a>
    <a href="https://instagram.com" target="_blank" rel="noopener">INSTAGRAM</a>
    <a href="https://youtube.com" target="_blank" rel="noopener">YOUTUBE</a>
  </div>

  <a class="header-logo" href="#hero">HẠ LONG<span>DISCOVERY</span></a>

  <a class="header-hotline" href="tel:+84829779999">📞 0829 77 9999</a>

  <button id="nav-toggle" aria-label="Mở menu" aria-expanded="false">
    <span></span><span></span><span></span>
  </button>

  <nav class="nav-scatter" aria-label="Điều hướng chính">
    <a href="#hero" class="nav-item nav-item--1">Trang chủ</a>
    <a href="#about" class="nav-item nav-item--2">Về Hạ Long</a>
    <a href="#gallery" class="nav-item nav-item--3">Cảnh đẹp</a>
    <a href="#cruise" class="nav-item nav-item--4">Du thuyền</a>
    <a href="#services" class="nav-item nav-item--5">Dịch vụ</a>
    <a href="#contact" class="nav-item nav-item--6">Liên hệ</a>
  </nav>

  <div id="nav-overlay" class="nav-overlay">
    <nav aria-label="Menu di động">
      <a href="#hero">Trang chủ</a>
      <a href="#about">Về Hạ Long</a>
      <a href="#gallery">Cảnh đẹp</a>
      <a href="#cruise">Du thuyền</a>
      <a href="#services">Dịch vụ</a>
      <a href="#contact">Liên hệ</a>
    </nav>
  </div>
</header>

<a class="mobile-cta-bar" href="tel:+84829779999">📞 Gọi ngay: 0829 77 9999</a>
```

- [ ] **Step 2: Add header/nav CSS to `index.css`**

```css
#site-header {
  position: relative;
  padding: 1.5rem var(--space-gutter) 0;
}

.header-social {
  position: absolute; top: 1.5rem; right: var(--space-gutter);
  display: flex; flex-direction: column; align-items: flex-end;
  font-size: 0.75rem; letter-spacing: 0.08em; gap: 0.35rem;
}

.header-logo {
  display: block; text-align: center;
  font-family: var(--font-heading); font-weight: 900;
  font-size: clamp(1.5rem, 2.5vw, 2.25rem);
  letter-spacing: 0.05em;
}
.header-logo span { display: block; font-size: 0.4em; font-weight: 400; letter-spacing: 0.3em; color: var(--color-accent-teal); }

.header-hotline {
  position: absolute; top: 1.5rem; left: var(--space-gutter);
  font-weight: 600; color: var(--color-accent-teal);
  display: none;
}
@media (min-width: 768px) { .header-hotline { display: block; } }

#nav-toggle {
  position: absolute; top: 1.5rem; right: var(--space-gutter);
  width: 48px; height: 48px; display: flex; flex-direction: column;
  justify-content: center; align-items: center; gap: 5px; z-index: 60;
}
@media (min-width: 768px) { #nav-toggle { display: none; } }
#nav-toggle span { width: 24px; height: 2px; background: var(--color-text-primary); transition: transform 0.3s var(--ease-out-soft), opacity 0.3s; }
#nav-toggle[aria-expanded="true"] span:nth-child(1) { transform: translateY(7px) rotate(45deg); }
#nav-toggle[aria-expanded="true"] span:nth-child(2) { opacity: 0; }
#nav-toggle[aria-expanded="true"] span:nth-child(3) { transform: translateY(-7px) rotate(-45deg); }

.nav-scatter { display: none; }
@media (min-width: 768px) {
  .nav-scatter {
    position: fixed; left: 0; right: 0; bottom: 2rem; z-index: 40;
    padding: 0 var(--space-gutter);
    display: flex; justify-content: space-between; align-items: flex-end;
    pointer-events: none;
  }
  .nav-item {
    pointer-events: auto;
    font-family: var(--font-heading); font-size: 1.15rem;
    padding: 0.5rem; transition: color 0.3s;
  }
  .nav-item:hover { color: var(--color-accent-teal); }
  .nav-item--1 { transform: translateY(-6px) rotate(-2deg); }
  .nav-item--2 { transform: translateY(10px) rotate(2deg); }
  .nav-item--3 { transform: translateY(-2px) rotate(-1deg); }
  .nav-item--4 { transform: translateY(14px) rotate(3deg); font-weight: 700; }
  .nav-item--5 { transform: translateY(-8px) rotate(-3deg); }
  .nav-item--6 { transform: translateY(6px) rotate(1deg); }
}

.nav-overlay {
  position: fixed; inset: 0; z-index: 50;
  background: var(--color-bg-primary);
  display: flex; align-items: center; justify-content: center;
  transform: translateY(-100%); transition: transform 0.4s var(--ease-out-soft);
}
.nav-overlay.is-open { transform: translateY(0); }
.nav-overlay nav { display: flex; flex-direction: column; gap: 1.5rem; text-align: center; }
.nav-overlay a { font-family: var(--font-heading); font-size: 2rem; min-height: 48px; }

.mobile-cta-bar {
  position: fixed; bottom: 0; left: 0; right: 0; z-index: 45;
  background: var(--color-accent-teal); color: #fff;
  text-align: center; padding: 0.9rem; font-weight: 600;
  min-height: 48px; display: flex; align-items: center; justify-content: center;
}
@media (min-width: 768px) { .mobile-cta-bar { display: none; } }
```

- [ ] **Step 3: Verify mobile nav toggling behavior**

```bash
"/c/Program Files/Google/Chrome/Application/chrome.exe" \
  --headless --disable-gpu --dump-dom --virtual-time-budget=2000 \
  "file:///C:/Users/ntkhu/OneDrive/Desktop/Website%20test/index.html" \
  > "/c/Users/ntkhu/OneDrive/Desktop/Website test/qa/dom.html"
```

Expected: `qa/dom.html` contains `id="nav-toggle"` and `id="nav-overlay" class="nav-overlay"` (not yet `is-open`, since it hasn't been clicked).

- [ ] **Step 4: Commit**

```bash
git add index.html index.css
git commit -m "feat: add header, scattered nav, mobile overlay menu, sticky call bar"
```

---

### Task 4: Hero section + visual comparison against reference

**Files:**
- Modify: `index.html`
- Modify: `index.css`

**Interfaces:**
- Consumes: `[data-animate]` engine (Task 2), image URLs #1–#3 from the table above.
- Produces: nothing consumed by later tasks (self-contained section).

- [ ] **Step 1: Fill `<section id="hero">` in `index.html`**

```html
<section id="hero" class="section hero">
  <p class="hero__tagline" data-animate="fade-up">Di sản thiên nhiên thế giới</p>

  <div class="hero__cards">
    <img class="hero__card hero__card--left" data-animate="fade-left"
         src="https://images.pexels.com/photos/14776271/pexels-photo-14776271.jpeg?cs=srgb&dl=pexels-quang-nguyen-vinh-222549-14776271.jpg&fm=jpg"
         alt="Nhũ đá lung linh trong lòng hang động Hạ Long" loading="eager">

    <img class="hero__card hero__card--center" data-animate="scale-in"
         src="https://images.pexels.com/photos/30667596/pexels-photo-30667596.jpeg?cs=srgb&dl=pexels-karolina-2031292-30667596.jpg&fm=jpg"
         alt="Toàn cảnh Vịnh Hạ Long với hàng nghìn đảo đá vôi và thuyền đánh cá" loading="eager">

    <img class="hero__card hero__card--right" data-animate="fade-right"
         src="https://images.pexels.com/photos/37042739/pexels-photo-37042739.jpeg?cs=srgb&dl=pexels-jenny-tran-2155428053-37042739.jpg&fm=jpg"
         alt="Du thuyền lướt qua những đảo đá vôi trên Vịnh Hạ Long" loading="eager">
  </div>

  <h1 class="hero__title" data-animate="fade-up">HẠ LONG<br>DISCOVERY</h1>

  <a class="hero__cta" href="#about" data-animate="scale-in">Khám phá ngay</a>

  <span class="hero__scroll-indicator" aria-hidden="true"></span>
</section>
```

- [ ] **Step 2: Add hero CSS to `index.css`**

```css
.hero {
  min-height: 100vh;
  padding-top: 6rem;
  display: flex; flex-direction: column; align-items: center; justify-content: center;
  gap: 3rem;
  position: relative;
  overflow: hidden;
}

.hero__tagline {
  position: absolute; top: 6rem; left: var(--space-gutter);
  font-family: var(--font-accent); font-size: clamp(1.5rem, 3vw, 2.25rem);
  transform: rotate(-4deg);
}

.hero__cards { position: relative; width: 100%; max-width: 1100px; height: clamp(320px, 55vw, 560px); }

.hero__card {
  position: absolute; object-fit: cover; border-radius: 4px;
  box-shadow: 0 30px 60px -20px rgba(26, 26, 26, 0.35);
  transition: transform 0.5s var(--ease-out-soft);
}
.hero__card:hover { transform: scale(1.03) rotate(0deg) !important; }

.hero__card--center {
  left: 50%; top: 0; width: min(38vw, 340px); height: 100%;
  transform: translateX(-50%) rotate(-1deg);
  z-index: 2;
}
.hero__card--left {
  left: 2%; top: 30%; width: min(26vw, 260px); height: 65%;
  transform: rotate(-6deg);
  z-index: 1;
}
.hero__card--right {
  right: 2%; top: 8%; width: min(26vw, 260px); height: 65%;
  transform: rotate(5deg);
  z-index: 1;
}

.hero__title {
  font-size: clamp(3rem, 8vw, 7rem);
  text-align: center; letter-spacing: -0.01em;
}

.hero__cta {
  padding: 1rem 2.5rem; border: 1.5px solid var(--color-text-primary);
  border-radius: 999px; font-weight: 600; letter-spacing: 0.05em;
  transition: background 0.3s, color 0.3s;
  min-height: 48px; display: flex; align-items: center;
}
.hero__cta:hover { background: var(--color-text-primary); color: var(--color-bg-primary); }

.hero__scroll-indicator {
  position: absolute; bottom: 6rem; left: 50%; transform: translateX(-50%);
  width: 1px; height: 40px; background: var(--color-text-muted);
}

@media (max-width: 767px) {
  .hero { gap: 2rem; padding-top: 5rem; }
  .hero__tagline { position: static; transform: rotate(-3deg); text-align: center; }
  .hero__cards { height: 380px; }
  .hero__card--left, .hero__card--right { width: 34vw; }
  .hero__card--center { width: 48vw; }
}
```

- [ ] **Step 3: Screenshot the hero and compare against the reference**

```bash
"/c/Program Files/Google/Chrome/Application/chrome.exe" \
  --headless --disable-gpu --hide-scrollbars \
  --screenshot="/c/Users/ntkhu/OneDrive/Desktop/Website test/qa/hero.png" \
  --window-size=1400,950 \
  "file:///C:/Users/ntkhu/OneDrive/Desktop/Website%20test/index.html"
```

Read `qa/hero.png` and `www.meech213.com_.png` side by side (via the Read tool). Check specifically: (a) three-card overlapping-rotated composition reads as one family, (b) tagline top-left / social top-right / wordmark centered-lower / scattered nav at bottom all present, (c) generous cream negative space matching the reference's density. Iterate on the CSS in Step 2 (card offsets, rotation degrees, gap sizes) until it matches — this is a visual judgment call, not a pixel diff.

- [ ] **Step 4: Commit**

```bash
git add index.html index.css qa/hero.png
git commit -m "feat: build hero section matching reference composition"
```

---

### Task 5: About section (stats counter)

**Files:**
- Modify: `index.html`
- Modify: `index.css`

**Interfaces:**
- Consumes: `[data-animate]` + `[data-counter]` engine (Task 2), image URL #4.

- [ ] **Step 1: Fill `<section id="about">`**

```html
<section id="about" class="section about">
  <div class="container about__grid">
    <div class="about__text" data-animate="fade-left">
      <h2>VỀ HẠ LONG</h2>
      <p>Vịnh Hạ Long là một trong những kỳ quan thiên nhiên đẹp nhất thế giới, nơi hàng nghìn đảo đá vôi kỳ vĩ vươn mình giữa làn nước xanh ngọc bích. Hai lần được UNESCO công nhận là Di sản Thiên nhiên Thế giới, Hạ Long mang trong mình vẻ đẹp huyền thoại được kiến tạo qua hàng triệu năm.</p>
      <p>Helios Company Ltd tự hào là đơn vị uy tín với <strong>15 năm kinh nghiệm</strong> trong lĩnh vực Bất động sản, Du lịch và Nghỉ dưỡng, mang đến những trải nghiệm cao cấp và trọn vẹn nhất tại vùng vịnh di sản này.</p>

      <div class="about__stats">
        <div class="about__stat">
          <span class="about__stat-number" data-counter="1969">0</span>
          <span class="about__stat-label">hòn đảo</span>
        </div>
        <div class="about__stat">
          <span class="about__stat-number" data-counter="2">0</span>
          <span class="about__stat-label">lần UNESCO công nhận</span>
        </div>
        <div class="about__stat">
          <span class="about__stat-number" data-counter="15">0</span>
          <span class="about__stat-label">năm kinh nghiệm Helios</span>
        </div>
      </div>
    </div>

    <img class="about__image" data-animate="fade-right"
         src="https://images.pexels.com/photos/35859002/pexels-photo-35859002.png?cs=srgb&dl=pexels-anh-nguyen-517648218-35859002.jpg&fm=jpg"
         alt="Đảo đá vôi ẩn hiện trong sương sớm trên Vịnh Hạ Long" loading="lazy">
  </div>
</section>
```

- [ ] **Step 2: Add About CSS**

```css
.about__grid {
  display: grid; grid-template-columns: 1fr; gap: 3rem; align-items: center;
}
@media (min-width: 1024px) { .about__grid { grid-template-columns: 1fr 0.9fr; gap: 5rem; } }

.about__text h2 { font-size: clamp(2.5rem, 5vw, 4rem); margin-bottom: 1.5rem; }
.about__text p { color: var(--color-text-muted); margin-bottom: 1.25rem; max-width: 60ch; }
.about__text strong { color: var(--color-accent-teal); }

.about__stats { display: flex; gap: 2.5rem; margin-top: 2.5rem; flex-wrap: wrap; }
.about__stat-number { display: block; font-family: var(--font-heading); font-size: 2.75rem; color: var(--color-accent-gold); }
.about__stat-label { color: var(--color-text-muted); font-size: 0.85rem; }

.about__image {
  width: 100%; aspect-ratio: 4 / 5; object-fit: cover; border-radius: 4px;
  transform: rotate(3deg);
  box-shadow: 0 30px 60px -20px rgba(26, 26, 26, 0.3);
}
@media (max-width: 767px) { .about__image { transform: rotate(1deg); } }
```

- [ ] **Step 3: Verify counters trigger**

Scroll `#about` into the initial viewport temporarily is unnecessary — instead confirm via dump-dom that the markup and `data-counter` attributes exist and `initCounters()` is wired (already tested generically in Task 2). Run the DOM-dump command from Task 1 Step 7 and check `qa/dom.html` contains `data-counter="1969"` and `data-counter="15"`.

- [ ] **Step 4: Commit**

```bash
git add index.html index.css
git commit -m "feat: add About section with UNESCO stats counter"
```

---

### Task 6: Gallery / Highlights section

**Files:**
- Modify: `index.html`
- Modify: `index.css`

**Interfaces:**
- Consumes: `[data-animate]` engine, image URLs #5–#9.

- [ ] **Step 1: Fill `<section id="gallery">`**

```html
<section id="gallery" class="section gallery">
  <div class="container">
    <h2 data-animate="fade-up">CẢNH ĐẸP NỔI BẬT</h2>
    <div class="gallery__grid">
      <figure class="gallery__card gallery__card--1 stagger-1" data-animate="scale-in">
        <img src="https://images.unsplash.com/photo-1646477250096-ed46b5da2052?fm=jpg&q=60&w=3000&auto=format&fit=crop&ixlib=rb-4.1.0" alt="Du khách khám phá lòng hang Sửng Sốt" loading="lazy">
        <figcaption><h3>Hang Sửng Sốt</h3><p>Kỳ quan nhũ đá lớn bậc nhất Hạ Long</p></figcaption>
      </figure>
      <figure class="gallery__card gallery__card--2 stagger-2" data-animate="scale-in">
        <img src="https://images.unsplash.com/photo-1669819894338-53ab7afc6958?fm=jpg&q=60&w=3000&auto=format&fit=crop&ixlib=rb-4.1.0" alt="Bãi biển yên bình tại đảo Ti Tốp" loading="lazy">
        <figcaption><h3>Đảo Ti Tốp</h3><p>Bãi cát trắng và điểm ngắm toàn cảnh vịnh</p></figcaption>
      </figure>
      <figure class="gallery__card gallery__card--3 stagger-3" data-animate="scale-in">
        <img src="https://images.pexels.com/photos/36907622/pexels-photo-36907622.jpeg?cs=srgb&dl=pexels-open-borders-36907622.jpg&fm=jpg" alt="Bậc đá dẫn vào cửa hang Đầu Gỗ" loading="lazy">
        <figcaption><h3>Hang Đầu Gỗ</h3><p>Hang động cổ kính giữa núi đá vôi</p></figcaption>
      </figure>
      <figure class="gallery__card gallery__card--4 stagger-4" data-animate="scale-in">
        <img src="https://images.pexels.com/photos/692426/pexels-photo-692426.jpeg?cs=srgb&dl=pexels-scott-vinnicombe-photo-692426.jpg&fm=jpg" alt="Trụ đá vôi sừng sững giữa mặt nước tại Quảng Ninh" loading="lazy">
        <figcaption><h3>Hòn Gà Chọi</h3><p>Biểu tượng đá vôi nổi tiếng của Hạ Long</p></figcaption>
      </figure>
      <figure class="gallery__card gallery__card--5 stagger-5" data-animate="scale-in">
        <img src="https://images.pexels.com/photos/33457514/pexels-photo-33457514.jpeg?cs=srgb&dl=pexels-nguyendesigner-33457514.jpg&fm=jpg" alt="Toàn cảnh khu vực ven biển Bãi Cháy" loading="lazy">
        <figcaption><h3>Bãi Cháy</h3><p>Khu du lịch sôi động ven bờ vịnh</p></figcaption>
      </figure>
    </div>
  </div>
</section>
```

- [ ] **Step 2: Add Gallery CSS**

```css
.gallery h2 { font-size: clamp(2.5rem, 5vw, 4rem); text-align: center; margin-bottom: 3rem; }

.gallery__grid {
  display: grid; grid-template-columns: 1fr; gap: 2.5rem;
}
@media (min-width: 768px) {
  .gallery__grid { grid-template-columns: repeat(6, 1fr); gap: 1.5rem; }
  .gallery__card--1 { grid-column: 1 / 4; transform: rotate(-2deg); }
  .gallery__card--2 { grid-column: 4 / 7; margin-top: 3rem; transform: rotate(2deg); }
  .gallery__card--3 { grid-column: 1 / 3; transform: rotate(3deg); }
  .gallery__card--4 { grid-column: 3 / 5; margin-top: -2rem; transform: rotate(-3deg); }
  .gallery__card--5 { grid-column: 5 / 7; transform: rotate(1deg); }
}

.gallery__card {
  position: relative; overflow: hidden; border-radius: 4px;
  box-shadow: 0 20px 40px -15px rgba(26, 26, 26, 0.25);
  transition: transform 0.4s var(--ease-out-soft);
}
.gallery__card:hover { transform: rotate(0deg) scale(1.02) !important; }
.gallery__card img { width: 100%; aspect-ratio: 3 / 4; object-fit: cover; transition: transform 0.5s; }
.gallery__card:hover img { transform: scale(1.08); }
.gallery__card figcaption {
  position: absolute; inset: auto 0 0 0; padding: 1.25rem;
  background: linear-gradient(to top, rgba(0,0,0,0.75), transparent);
  color: #fff; opacity: 0; transition: opacity 0.3s;
}
.gallery__card:hover figcaption { opacity: 1; }
.gallery__card h3 { font-size: 1.25rem; }
.gallery__card p { font-size: 0.85rem; color: #eee; }
```

- [ ] **Step 3: Verify via screenshot**

```bash
"/c/Program Files/Google/Chrome/Application/chrome.exe" \
  --headless --disable-gpu --hide-scrollbars \
  --screenshot="/c/Users/ntkhu/OneDrive/Desktop/Website test/qa/gallery.png" \
  --window-size=1400,1400 \
  "file:///C:/Users/ntkhu/OneDrive/Desktop/Website%20test/index.html"
```

Read `qa/gallery.png` and confirm the five cards form an asymmetric, rotated, magazine-style grid (not a plain even grid).

- [ ] **Step 4: Commit**

```bash
git add index.html index.css
git commit -m "feat: add Gallery highlights section with asymmetric rotated cards"
```

---

### Task 7: Cruise & Tours section

**Files:**
- Modify: `index.html`
- Modify: `index.css`

**Interfaces:**
- Consumes: `[data-animate]` engine, image URLs #10–#11.

- [ ] **Step 1: Fill `<section id="cruise">`**

```html
<section id="cruise" class="section cruise">
  <div class="container">
    <h2 data-animate="fade-up">DU THUYỀN &amp; TOUR</h2>
    <div class="cruise__scroller">
      <article class="cruise__card stagger-1" data-animate="fade-up">
        <img src="https://images.pexels.com/photos/31387030/pexels-photo-31387030.jpeg?cs=srgb&dl=pexels-zsuzsa-zsuzsa-127738300-31387030.jpg&fm=jpg" alt="Du thuyền cao cấp giữa vịnh nước xanh ngọc" loading="lazy">
        <div class="cruise__card-body">
          <h3>Du thuyền Ngày</h3>
          <p>6 giờ · Thăm hang Sửng Sốt, đảo Ti Tốp, chèo kayak</p>
          <span class="cruise__price">Từ 1.590.000đ</span>
          <a class="cruise__cta" href="#contact">Đặt tour ngay</a>
        </div>
      </article>
      <article class="cruise__card stagger-2" data-animate="fade-up">
        <img src="https://images.unsplash.com/photo-1668000018482-a02acf02b22a?fm=jpg&q=60&w=3000&auto=format&fit=crop&ixlib=rb-4.1.0" alt="Du thuyền lúc hoàng hôn trên Vịnh Hạ Long" loading="lazy">
        <div class="cruise__card-body">
          <h3>Du thuyền 2N1Đ</h3>
          <p>Nghỉ đêm trên vịnh · Ngắm hoàng hôn · Ẩm thực hải sản</p>
          <span class="cruise__price">Từ 3.290.000đ</span>
          <a class="cruise__cta" href="#contact">Đặt tour ngay</a>
        </div>
      </article>
    </div>
  </div>
</section>
```

- [ ] **Step 2: Add Cruise CSS**

```css
.cruise h2 { font-size: clamp(2.5rem, 5vw, 4rem); margin-bottom: 3rem; }

.cruise__scroller {
  display: flex; gap: 2rem; overflow-x: auto; scroll-snap-type: x mandatory;
  padding-bottom: 1rem; -webkit-overflow-scrolling: touch;
}
.cruise__card {
  flex: 0 0 min(85vw, 480px); scroll-snap-align: start;
  border-radius: 4px; overflow: hidden;
  box-shadow: 0 20px 40px -15px rgba(26, 26, 26, 0.25);
  background: #fff;
}
.cruise__card img { width: 100%; aspect-ratio: 16 / 10; object-fit: cover; }
.cruise__card-body { padding: 1.5rem; }
.cruise__card-body h3 { font-size: 1.5rem; margin-bottom: 0.5rem; }
.cruise__card-body p { color: var(--color-text-muted); margin-bottom: 1rem; }
.cruise__price { display: block; color: var(--color-accent-gold); font-weight: 600; margin-bottom: 1rem; }
.cruise__cta {
  display: inline-flex; align-items: center; min-height: 48px; padding: 0 1.5rem;
  background: var(--color-accent-teal); color: #fff; border-radius: 999px; font-weight: 600;
}
```

- [ ] **Step 3: Verify horizontal scroll works and is not clipped**

```bash
"/c/Program Files/Google/Chrome/Application/chrome.exe" \
  --headless --disable-gpu --hide-scrollbars \
  --screenshot="/c/Users/ntkhu/OneDrive/Desktop/Website test/qa/cruise-mobile.png" \
  --window-size=390,900 \
  "file:///C:/Users/ntkhu/OneDrive/Desktop/Website%20test/index.html"
```

Read `qa/cruise-mobile.png`; confirm one card is fully visible with a hint of the next card peeking in (indicating scrollability), not a broken/overflowing layout.

- [ ] **Step 4: Commit**

```bash
git add index.html index.css
git commit -m "feat: add Cruise & Tours horizontal-scroll section"
```

---

### Task 8: Experiences section (bento grid)

**Files:**
- Modify: `index.html`
- Modify: `index.css`

**Interfaces:**
- Consumes: `[data-animate]` engine, image URLs #12–#13.

- [ ] **Step 1: Fill `<section id="experiences">`**

```html
<section id="experiences" class="section experiences">
  <div class="container">
    <h2 data-animate="fade-up">TRẢI NGHIỆM</h2>
    <div class="bento">
      <div class="bento__item bento__item--large" data-animate="scale-in">
        <img src="https://images.unsplash.com/photo-1697850084120-4896a446a04d?fm=jpg&q=60&w=3000&auto=format&fit=crop&ixlib=rb-4.1.0" alt="Du khách chèo kayak xuyên hang động" loading="lazy">
        <h3>Chèo Kayak</h3>
      </div>
      <div class="bento__item" data-animate="scale-in">
        <img src="https://images.unsplash.com/photo-1759853700845-10edf8eef6a8?fm=jpg&q=60&w=3000&auto=format&fit=crop&ixlib=rb-4.1.0" alt="Làng chài nổi giữa những đảo đá vôi" loading="lazy">
        <h3>Thăm làng chài</h3>
      </div>
      <div class="bento__item bento__item--text" data-animate="scale-in">
        <h3>Tắm biển</h3>
        <p>Thư giãn trên những bãi cát trắng mịn</p>
      </div>
      <div class="bento__item bento__item--text" data-animate="scale-in">
        <h3>Câu mực đêm</h3>
        <p>Trải nghiệm nghề chài lưới truyền thống</p>
      </div>
    </div>
  </div>
</section>
```

- [ ] **Step 2: Add bento grid CSS**

```css
.experiences h2 { font-size: clamp(2.5rem, 5vw, 4rem); margin-bottom: 3rem; }

.bento {
  display: grid; grid-template-columns: 1fr; gap: 1.25rem;
}
@media (min-width: 768px) {
  .bento { grid-template-columns: repeat(4, 1fr); grid-auto-rows: 180px; }
  .bento__item--large { grid-column: span 2; grid-row: span 2; }
}

.bento__item {
  position: relative; border-radius: 4px; overflow: hidden;
  background: var(--color-bg-secondary);
}
.bento__item img { width: 100%; height: 100%; object-fit: cover; min-height: 220px; }
.bento__item--large img, .bento__item:not(.bento__item--text) img { position: absolute; inset: 0; }
.bento__item h3 {
  position: relative; z-index: 1; padding: 1.25rem; color: #fff;
  font-size: 1.35rem;
}
.bento__item:not(.bento__item--text) { color: #fff; }
.bento__item:not(.bento__item--text)::after {
  content: ''; position: absolute; inset: 0;
  background: linear-gradient(to top, rgba(0,0,0,0.55), transparent 60%);
}
.bento__item--text { display: flex; flex-direction: column; justify-content: center; padding: 1.5rem; }
.bento__item--text h3 { padding: 0; color: var(--color-text-primary); margin-bottom: 0.5rem; }
.bento__item--text p { color: var(--color-text-muted); font-size: 0.9rem; }
```

- [ ] **Step 3: Verify layout via screenshot**

```bash
"/c/Program Files/Google/Chrome/Application/chrome.exe" \
  --headless --disable-gpu --hide-scrollbars \
  --screenshot="/c/Users/ntkhu/OneDrive/Desktop/Website test/qa/experiences.png" \
  --window-size=1400,1200 \
  "file:///C:/Users/ntkhu/OneDrive/Desktop/Website%20test/index.html"
```

Confirm the large kayak tile spans 2×2 with the other three tiles filling around it.

- [ ] **Step 4: Commit**

```bash
git add index.html index.css
git commit -m "feat: add Experiences bento grid section"
```

---

### Task 9: Cuisine section

**Files:**
- Modify: `index.html`
- Modify: `index.css`

**Interfaces:**
- Consumes: `[data-animate]` engine, image URLs #14–#15.

- [ ] **Step 1: Fill `<section id="cuisine">`**

```html
<section id="cuisine" class="section cuisine">
  <div class="container cuisine__grid">
    <img class="cuisine__image cuisine__image--1" data-animate="scale-in"
         src="https://images.unsplash.com/photo-1565878026031-b79b3c9baf01?fm=jpg&q=60&w=3000&auto=format&fit=crop&ixlib=rb-4.1.0"
         alt="Chả mực nướng thơm lừng đặc sản Hạ Long" loading="lazy">
    <div class="cuisine__text" data-animate="fade-up">
      <h2>ẨM THỰC HẠ LONG</h2>
      <p>Chả mực giã tay, hàu nướng mỡ hành, sá sùng rang giòn, bánh gật gù chấm nước mắm — mỗi món ăn Quảng Ninh đều mang hương vị đậm đà của biển cả, được chế biến từ nguyên liệu tươi ngon nhất mỗi ngày.</p>
    </div>
    <img class="cuisine__image cuisine__image--2" data-animate="scale-in"
         src="https://plus.unsplash.com/premium_photo-1753126769826-e6b78dac47c3?fm=jpg&q=60&w=3000&auto=format&fit=crop&ixlib=rb-4.1.0"
         alt="Bàn tiệc hải sản tươi ngon vùng biển" loading="lazy">
  </div>
</section>
```

- [ ] **Step 2: Add Cuisine CSS**

```css
.cuisine__grid {
  display: grid; grid-template-columns: 1fr; gap: 2rem; align-items: center;
}
@media (min-width: 1024px) {
  .cuisine__grid { grid-template-columns: 1fr 1.1fr 1fr; gap: 1.5rem; }
}
.cuisine__image { aspect-ratio: 3 / 4; object-fit: cover; border-radius: 4px; box-shadow: 0 20px 40px -15px rgba(26,26,26,0.25); }
.cuisine__image--1 { transform: rotate(-3deg); }
.cuisine__image--2 { transform: rotate(3deg); margin-top: 2rem; }
.cuisine__text h2 { font-size: clamp(2.25rem, 4.5vw, 3.5rem); margin-bottom: 1.25rem; }
.cuisine__text p { color: var(--color-text-muted); }
```

- [ ] **Step 3: Verify via DOM dump that both images and text render**

Run the Task 1 Step 7 dump-dom command; confirm `qa/dom.html` contains `cuisine__image--1` and `cuisine__image--2`.

- [ ] **Step 4: Commit**

```bash
git add index.html index.css
git commit -m "feat: add Cuisine magazine-style section"
```

---

### Task 10: Services section

**Files:**
- Modify: `index.html`
- Modify: `index.css`

**Interfaces:**
- Consumes: `[data-animate]` engine, image URL #16.

- [ ] **Step 1: Fill `<section id="services">`**

```html
<section id="services" class="section services">
  <div class="container">
    <h2 data-animate="fade-up">DỊCH VỤ</h2>
    <div class="services__grid">
      <div class="services__card stagger-1" data-animate="fade-up">
        <span class="services__icon" aria-hidden="true">🏨</span>
        <h3>Khách sạn &amp; Resort</h3>
        <p>Nghỉ dưỡng cao cấp với tầm nhìn hướng vịnh</p>
        <a href="#contact">Liên hệ →</a>
      </div>
      <div class="services__card stagger-2" data-animate="fade-up">
        <span class="services__icon" aria-hidden="true">🚗</span>
        <h3>Cho thuê xe</h3>
        <p>Xe riêng đưa đón sân bay và các điểm tham quan</p>
        <a href="#contact">Liên hệ →</a>
      </div>
      <div class="services__card stagger-3" data-animate="fade-up">
        <span class="services__icon" aria-hidden="true">🧭</span>
        <h3>Hướng dẫn viên</h3>
        <p>Đội ngũ hướng dẫn viên bản địa giàu kinh nghiệm</p>
        <a href="#contact">Liên hệ →</a>
      </div>
      <div class="services__card stagger-4" data-animate="fade-up">
        <span class="services__icon" aria-hidden="true">🎟️</span>
        <h3>Vé tham quan</h3>
        <p>Đặt vé nhanh chóng cho mọi điểm đến trong vịnh</p>
        <a href="#contact">Liên hệ →</a>
      </div>
    </div>
    <img class="services__image" data-animate="fade-left"
         src="https://images.unsplash.com/photo-1718942899965-4fc10607d805?fm=jpg&q=60&w=3000&auto=format&fit=crop&ixlib=rb-4.1.0"
         alt="Phòng nghỉ resort cao cấp hướng biển" loading="lazy">
  </div>
</section>
```

- [ ] **Step 2: Add Services CSS**

```css
.services h2 { font-size: clamp(2.5rem, 5vw, 4rem); margin-bottom: 3rem; }

.services__grid {
  display: grid; grid-template-columns: 1fr; gap: 1.5rem; margin-bottom: 3rem;
}
@media (min-width: 640px) { .services__grid { grid-template-columns: repeat(2, 1fr); } }
@media (min-width: 1024px) { .services__grid { grid-template-columns: repeat(4, 1fr); } }

.services__card {
  padding: 2rem 1.5rem; background: var(--color-bg-secondary); border-radius: 4px;
  transition: transform 0.3s var(--ease-out-soft);
}
.services__card:hover { transform: translateY(-6px); }
.services__icon { font-size: 2.5rem; display: block; margin-bottom: 1rem; }
.services__card h3 { font-size: 1.15rem; margin-bottom: 0.5rem; }
.services__card p { color: var(--color-text-muted); font-size: 0.9rem; margin-bottom: 1rem; }
.services__card a { color: var(--color-accent-teal); font-weight: 600; min-height: 48px; display: inline-flex; align-items: center; }

.services__image { width: 100%; aspect-ratio: 21 / 9; object-fit: cover; border-radius: 4px; }
```

- [ ] **Step 3: Verify via screenshot at tablet width**

```bash
"/c/Program Files/Google/Chrome/Application/chrome.exe" \
  --headless --disable-gpu --hide-scrollbars \
  --screenshot="/c/Users/ntkhu/OneDrive/Desktop/Website test/qa/services-tablet.png" \
  --window-size=900,1200 \
  "file:///C:/Users/ntkhu/OneDrive/Desktop/Website%20test/index.html"
```

Confirm the 4 cards wrap to a 2×2 grid cleanly at tablet width (no overflow or squashed text).

- [ ] **Step 4: Commit**

```bash
git add index.html index.css
git commit -m "feat: add Services section"
```

---

### Task 11: Blog section

**Files:**
- Modify: `index.html`
- Modify: `index.css`

**Interfaces:**
- Consumes: `[data-animate]` engine, image URLs #17–#19.

- [ ] **Step 1: Fill `<section id="blog">`**

```html
<section id="blog" class="section blog">
  <div class="container">
    <h2 data-animate="fade-up">BLOG DU LỊCH</h2>
    <div class="blog__grid">
      <article class="blog__card stagger-1" data-animate="fade-up">
        <img src="https://images.pexels.com/photos/36762633/pexels-photo-36762633.jpeg?cs=srgb&dl=pexels-alex-vo-2157406627-36762633.jpg&fm=jpg" alt="Đảo đá vôi và làn nước ngọc bích tại Vịnh Hạ Long" loading="lazy">
        <h3>5 điểm ngắm hoàng hôn đẹp nhất Vịnh Hạ Long</h3>
        <p>Gợi ý những vị trí lý tưởng để đón khoảnh khắc mặt trời lặn trên vịnh...</p>
      </article>
      <article class="blog__card stagger-2" data-animate="fade-up">
        <img src="https://images.pexels.com/photos/28356817/pexels-photo-28356817.jpeg?cs=srgb&dl=pexels-flaval-28356817.jpg&fm=jpg" alt="Quần đảo đá vôi nổi bật dưới nắng tại Hạ Long" loading="lazy">
        <h3>Kinh nghiệm chọn du thuyền phù hợp cho gia đình</h3>
        <p>Những lưu ý quan trọng khi lựa chọn hành trình khám phá vịnh...</p>
      </article>
      <article class="blog__card stagger-3" data-animate="fade-up">
        <img src="https://images.unsplash.com/photo-1663602020492-ee3aea145f2b?fm=jpg&q=60&w=3000&auto=format&fit=crop&ixlib=rb-4.1.0" alt="Nhìn từ hang Sửng Sốt xuống toàn cảnh Vịnh Hạ Long" loading="lazy">
        <h3>Hang Sửng Sốt — kỳ quan không thể bỏ lỡ</h3>
        <p>Khám phá hang động lớn và đẹp bậc nhất trong quần thể Vịnh Hạ Long...</p>
      </article>
    </div>
  </div>
</section>
```

- [ ] **Step 2: Add Blog CSS**

```css
.blog h2 { font-size: clamp(2.5rem, 5vw, 4rem); margin-bottom: 3rem; }

.blog__grid { display: grid; grid-template-columns: 1fr; gap: 2rem; }
@media (min-width: 768px) { .blog__grid { grid-template-columns: repeat(3, 1fr); } }

.blog__card img {
  width: 100%; aspect-ratio: 4 / 3; object-fit: cover; border-radius: 4px;
  margin-bottom: 1.25rem;
  clip-path: inset(0 100% 0 0);
  transition: clip-path 0.7s var(--ease-out-soft);
}
.blog__card.is-visible img,
.blog__card[data-animate].is-visible img { clip-path: inset(0 0 0 0); }
.blog__card h3 { font-size: 1.35rem; margin-bottom: 0.5rem; }
.blog__card p { color: var(--color-text-muted); font-size: 0.9rem; }
```

- [ ] **Step 3: Verify wipe-reveal is wired**

Run the Task 1 Step 7 dump-dom command; confirm each `.blog__card` carries `is-visible` after load (blog sits further down the page, so this check specifically requires the section to already be in the initial viewport at the chosen `--window-size`; use `--window-size=1400,4000` for this one check to force blog above the fold, then confirm `class="blog__card is-visible"` appears in `qa/dom.html`).

- [ ] **Step 4: Commit**

```bash
git add index.html index.css
git commit -m "feat: add Blog section with image wipe-reveal"
```

---

### Task 12: Contact section + Footer

**Files:**
- Modify: `index.html`
- Modify: `index.css`

**Interfaces:**
- Consumes: `[data-animate]` engine.

- [ ] **Step 1: Fill `<section id="contact">`**

```html
<section id="contact" class="section contact">
  <div class="container contact__grid">
    <div class="contact__info" data-animate="fade-up">
      <h2>LIÊN HỆ</h2>
      <a class="contact__hotline" href="tel:+84829779999">📞 0829 77 9999</a>
      <p><strong>Helios Company Ltd</strong><br>Bất động sản · Du lịch · Nghỉ dưỡng</p>
      <p>Email: <a href="mailto:contact@heliosco.vn">contact@heliosco.vn</a></p>
      <p>Địa chỉ: Bãi Cháy, TP. Hạ Long, Quảng Ninh, Việt Nam</p>
      <div class="contact__social">
        <a href="mailto:contact@heliosco.vn">Email</a>
        <a href="https://facebook.com" target="_blank" rel="noopener">Facebook</a>
        <a href="https://instagram.com" target="_blank" rel="noopener">Instagram</a>
        <a href="https://youtube.com" target="_blank" rel="noopener">YouTube</a>
      </div>
    </div>

    <form class="contact__form" data-animate="fade-up">
      <label>Họ tên<input type="text" name="name" required></label>
      <label>Số điện thoại<input type="tel" name="phone" required></label>
      <label>Email<input type="email" name="email"></label>
      <label>Lời nhắn<textarea name="message" rows="4"></textarea></label>
      <button type="submit">Gửi liên hệ</button>
    </form>
  </div>

  <iframe class="contact__map" data-animate="fade-up"
    src="https://www.google.com/maps?q=H%E1%BA%A1+Long+Bay,+Qu%E1%BA%A3ng+Ninh,+Vietnam&output=embed"
    loading="lazy" title="Bản đồ Vịnh Hạ Long"></iframe>
</section>

<footer id="site-footer">
  <div class="container footer__grid">
    <div data-animate="fade-up">
      <p class="footer__logo">HẠ LONG DISCOVERY</p>
      <p>Helios Company Ltd — 15 năm kinh nghiệm Bất động sản · Du lịch · Nghỉ dưỡng</p>
    </div>
    <nav class="footer__links" data-animate="fade-up">
      <a href="#hero">Trang chủ</a>
      <a href="#about">Về Hạ Long</a>
      <a href="#gallery">Cảnh đẹp</a>
      <a href="#cruise">Du thuyền</a>
      <a href="#services">Dịch vụ</a>
      <a href="#contact">Liên hệ</a>
    </nav>
    <div class="footer__social" data-animate="fade-up">
      <a href="mailto:contact@heliosco.vn">Email</a>
      <a href="https://facebook.com" target="_blank" rel="noopener">Facebook</a>
      <a href="https://instagram.com" target="_blank" rel="noopener">Instagram</a>
      <a href="https://youtube.com" target="_blank" rel="noopener">YouTube</a>
    </div>
  </div>
  <p class="footer__copyright">© 2026 Hạ Long Discovery — Helios Company Ltd. All rights reserved.</p>
</footer>
```

- [ ] **Step 2: Add Contact + Footer CSS**

```css
.contact__grid { display: grid; grid-template-columns: 1fr; gap: 3rem; margin-bottom: 3rem; }
@media (min-width: 1024px) { .contact__grid { grid-template-columns: 1fr 1fr; } }

.contact__info h2 { font-size: clamp(2.5rem, 5vw, 4rem); margin-bottom: 1.5rem; }
.contact__hotline {
  display: inline-block; font-family: var(--font-heading); font-size: clamp(2rem, 4vw, 2.75rem);
  color: var(--color-accent-teal); margin-bottom: 1.5rem;
}
.contact__info p { margin-bottom: 0.75rem; color: var(--color-text-muted); }
.contact__info a { color: var(--color-text-primary); }
.contact__social { display: flex; gap: 1.25rem; margin-top: 1rem; flex-wrap: wrap; }
.contact__social a { min-height: 48px; display: inline-flex; align-items: center; font-weight: 600; }

.contact__form { display: flex; flex-direction: column; gap: 1.25rem; }
.contact__form label { display: flex; flex-direction: column; gap: 0.4rem; font-size: 0.9rem; color: var(--color-text-muted); }
.contact__form input, .contact__form textarea {
  font-size: 16px; padding: 0.85rem 1rem; border: 1px solid var(--color-bg-secondary);
  border-radius: 4px; background: var(--color-bg-secondary); min-height: 48px;
}
.contact__form textarea { min-height: 100px; }
.contact__form button {
  min-height: 48px; background: var(--color-accent-teal); color: #fff;
  border-radius: 999px; font-weight: 600;
}

.contact__map { width: 100%; height: 400px; border: 0; border-radius: 4px; }

#site-footer { background: var(--color-bg-secondary); padding: var(--space-section) 0 6rem; }
.footer__grid { display: grid; grid-template-columns: 1fr; gap: 2rem; }
@media (min-width: 768px) { .footer__grid { grid-template-columns: 2fr 1fr 1fr; } }
.footer__logo { font-family: var(--font-heading); font-size: 1.5rem; margin-bottom: 0.5rem; }
.footer__links, .footer__social { display: flex; flex-direction: column; gap: 0.75rem; }
.footer__links a, .footer__social a { min-height: 48px; display: flex; align-items: center; }
.footer__copyright { text-align: center; margin-top: 3rem; color: var(--color-text-muted); font-size: 0.85rem; }

@media (max-width: 767px) { #site-footer { padding-bottom: 5rem; } }
```

- [ ] **Step 3: Verify the hotline is a real tel: link**

Run the Task 1 Step 7 dump-dom command; confirm `qa/dom.html` contains `href="tel:+84829779999"` at least twice (header + contact section).

- [ ] **Step 4: Commit**

```bash
git add index.html index.css
git commit -m "feat: add Contact section and Footer"
```

---

### Task 13: Full responsive audit across breakpoints

**Files:**
- Modify: `index.css` (fixes only — no new sections)

**Interfaces:**
- Consumes: the complete page from Tasks 1–12.

- [ ] **Step 1: Screenshot the full page at each required breakpoint**

```bash
for w in 360 768 1200 1600; do
  "/c/Program Files/Google/Chrome/Application/chrome.exe" \
    --headless --disable-gpu --hide-scrollbars \
    --screenshot="/c/Users/ntkhu/OneDrive/Desktop/Website test/qa/full-$w.png" \
    --window-size=$w,3000 \
    "file:///C:/Users/ntkhu/OneDrive/Desktop/Website%20test/index.html"
done
```

- [ ] **Step 2: Review each screenshot with the Read tool**

For each of `qa/full-360.png`, `qa/full-768.png`, `qa/full-1200.png`, `qa/full-1600.png`, check: no horizontal overflow, nav/menu usable at that width, hero cards don't collide with the tagline or scattered nav, sticky mobile CTA bar doesn't cover form inputs or the footer's last links at 360px width, touch targets look ≥48px. Fix any issues found directly in `index.css` (media queries already scaffolded per-section in Tasks 4–12 — extend or adjust their breakpoint values rather than adding new section markup).

- [ ] **Step 3: Re-screenshot after fixes to confirm resolution**

Re-run Step 1's loop and re-review the four images until no issues remain.

- [ ] **Step 4: Commit**

```bash
git add index.css
git commit -m "fix: resolve responsive layout issues across breakpoints"
```

---

### Task 14: SEO & performance finalization

**Files:**
- Modify: `index.html`

**Interfaces:**
- Consumes: final section content from Tasks 1–13.

- [ ] **Step 1: Add Schema.org `TouristDestination` JSON-LD before `</head>`**

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TouristDestination",
  "name": "Vịnh Hạ Long",
  "description": "Di sản Thiên nhiên Thế giới UNESCO tại Quảng Ninh, Việt Nam.",
  "url": "https://example.com",
  "image": "https://images.pexels.com/photos/30667596/pexels-photo-30667596.jpeg?cs=srgb&dl=pexels-karolina-2031292-30667596.jpg&fm=jpg",
  "touristType": ["Family", "Adventure", "Luxury"],
  "provider": {
    "@type": "TravelAgency",
    "name": "Helios Company Ltd",
    "telephone": "+84829779999"
  }
}
</script>
```

- [ ] **Step 2: Audit every `<img>` for `alt` and `loading` attributes**

Grep the file: `grep -c '<img' index.html` and `grep -c 'alt="' index.html` — the two counts must match. Confirm hero images use `loading="eager"` and every other image uses `loading="lazy"` (already the case from Tasks 4–11; this step is the final check, not new work).

- [ ] **Step 3: Confirm exactly one `<h1>`**

`grep -o '<h1' index.html | wc -l` must output `1`.

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "feat: add structured data and finalize SEO/perf audit"
```

---

### Task 15: Final full-page visual QA against reference

**Files:**
- None (verification-only task; fixes go back into the relevant section's CSS if issues are found)

**Interfaces:**
- Consumes: the complete site.

- [ ] **Step 1: Re-screenshot the hero at the same window size used in Task 4**

```bash
"/c/Program Files/Google/Chrome/Application/chrome.exe" \
  --headless --disable-gpu --hide-scrollbars \
  --screenshot="/c/Users/ntkhu/OneDrive/Desktop/Website test/qa/hero-final.png" \
  --window-size=1400,950 \
  "file:///C:/Users/ntkhu/OneDrive/Desktop/Website%20test/index.html"
```

- [ ] **Step 2: Read `qa/hero-final.png` next to `www.meech213.com_.png` one more time**

Confirm the composition family still matches after all later sections' CSS was added (shared classes like `.container` or `.section` could have shifted hero spacing). Fix in `index.css` if anything regressed.

- [ ] **Step 3: Full-page scroll-through screenshot at desktop width**

```bash
"/c/Program Files/Google/Chrome/Application/chrome.exe" \
  --headless --disable-gpu --hide-scrollbars \
  --screenshot="/c/Users/ntkhu/OneDrive/Desktop/Website test/qa/full-page-final.png" \
  --window-size=1400,6000 \
  "file:///C:/Users/ntkhu/OneDrive/Desktop/Website%20test/index.html"
```

Read it top to bottom; confirm every section (Hero, About, Gallery, Cruise, Experiences, Cuisine, Services, Blog, Contact, Footer) reads as one coherent editorial-luxury family — consistent spacing rhythm, consistent card rotation language, no leftover empty sections.

- [ ] **Step 4: Final commit**

```bash
git add -A
git commit -m "chore: final visual QA pass for Ha Long Discovery site"
```

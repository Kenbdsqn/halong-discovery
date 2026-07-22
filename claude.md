# Hạ Long Bay Tourism Website — Project Guide

## 🌊 Tổng Quan Dự Án

Đây là một website giới thiệu du lịch Vịnh Hạ Long, Quảng Ninh — Di sản Thiên nhiên Thế giới UNESCO. Website hướng đến đối tượng khách du lịch trong nước và quốc tế, với mục tiêu truyền tải vẻ đẹp kỳ vĩ của Hạ Long thông qua trải nghiệm web cao cấp, hiện đại.

**Tên dự án:** Hạ Long Discovery  
**Chủ đầu tư:** Helios Company Ltd  
**Ngôn ngữ chính:** Tiếng Việt (có hỗ trợ Tiếng Anh)  
**Đối tượng:** Khách du lịch, người yêu thiên nhiên, travel bloggers  

---

## 🏢 Thông Tin Công Ty — Helios Company Ltd

**Tên công ty:** Helios Company Ltd  
**Lĩnh vực hoạt động:** Bất động sản · Du lịch · Nghỉ dưỡng  
**Kinh nghiệm:** 15 năm trong ngành  
**Hotline:** 0829 77 9999  

### Giới thiệu công ty
Helios Company Ltd là đơn vị uy tín với **15 năm kinh nghiệm** hoạt động trong lĩnh vực **Bất động sản, Du lịch và Nghỉ dưỡng**. Công ty cam kết mang đến cho khách hàng những trải nghiệm du lịch cao cấp, dịch vụ chuyên nghiệp tại Vịnh Hạ Long — Di sản Thiên nhiên Thế giới UNESCO.

### Thông tin hiển thị trên website
- **Header/Footer:** Hiển thị logo hoặc tên "Helios Company Ltd" và hotline **0829 77 9999**
- **About Section:** Giới thiệu về công ty, lĩnh vực hoạt động, năm kinh nghiệm
- **Contact Section:** Đầy đủ thông tin liên hệ với hotline nổi bật
- **Trust badges:** Hiển thị "15 năm kinh nghiệm", các lĩnh vực hoạt động như social proof

---

## 🎨 Design Style — Editorial / Magazine Luxury

### Phong cách tham khảo
Lấy cảm hứng từ website [meech213.com](https://www.meech213.com/) — phong cách editorial/magazine cao cấp, được điều chỉnh phù hợp với chủ đề du lịch thiên nhiên.

### Nguyên tắc thiết kế cốt lõi

1. **Layout phi đối xứng (Asymmetric Layout)**
   - Hình ảnh cảnh đẹp Hạ Long xếp chồng, xoay nhẹ (rotated cards) tạo cảm giác như trang tạp chí cao cấp
   - Sử dụng CSS Grid và Flexbox kết hợp để tạo bố cục sáng tạo, phá vỡ lưới truyền thống
   - Các phần tử được đặt tự do, tạo chiều sâu thị giác với z-index và transform

2. **Typography nghệ thuật**
   - Font chính (Heading): **Playfair Display** hoặc **Cormorant Garamond** — serif sang trọng, cổ điển
   - Font phụ (Body): **Inter** hoặc **Be Vietnam Pro** (hỗ trợ tiếng Việt tốt) — sans-serif hiện đại, dễ đọc
   - Font accent/tagline: **Dancing Script** hoặc **Great Vibes** — handwriting cho các câu tagline
   - Kích thước heading cực lớn (clamp responsive): 4rem–8rem cho hero section
   - Sử dụng mix-blend-mode, text stroke, hoặc gradient text cho hiệu ứng typography đặc biệt

3. **Bảng màu (Color Palette)**
   - Nền chính: `#FAF8F5` (warm off-white/cream) — tạo cảm giác ấm áp, sang trọng
   - Nền phụ: `#F0EDE8` (light beige)
   - Chữ chính: `#1A1A1A` (near-black)
   - Chữ phụ/muted: `#8A8A8A` (warm gray)
   - Accent chính: `#0E7C6B` (teal/emerald — gợi biển Hạ Long)
   - Accent phụ: `#D4A853` (gold — gợi hoàng hôn trên vịnh)
   - Accent nhấn: `#1B4D6E` (deep ocean blue)

4. **Hình ảnh & Visual**
   - Hình ảnh lớn, chất lượng cao về cảnh Hạ Long (vịnh, hang động, du thuyền, làng chài)
   - Hiệu ứng parallax scrolling cho hình ảnh nền
   - Hình ảnh có góc xoay nhẹ (2-5 độ), đổ bóng mềm, tạo cảm giác "floating"
   - Hover effects: scale nhẹ, thay đổi rotation, reveal caption
   - Sử dụng clip-path hoặc mask để tạo hình dạng ảnh độc đáo khi cần

5. **Animation & Micro-interactions — ⚠️ BẮT BUỘC cho MỌI SECTION**
   
   > **QUY TẮC VÀNG:** Mọi section trên website PHẢI có scroll animation. Không section nào được phép xuất hiện tĩnh — tất cả phải animate khi người dùng scroll đến.
   
   **Công nghệ:** Intersection Observer API (không dùng thư viện bên ngoài)
   
   **Scroll Animation cho từng section:**
   - **Hero:** Parallax background + text fade-in từ dưới lên + CTA button scale-in
   - **About/Giới thiệu:** Text slide-in từ trái, ảnh slide-in từ phải + stats counter animation (đếm số từ 0)
   - **Gallery/Cảnh đẹp:** Cards stagger fade-in (lần lượt từng card) + rotation reveal
   - **Cruise & Tours:** Cards slide-up với stagger delay + hover lift effect
   - **Experiences:** Bento grid items fade-in + scale từ nhỏ đến lớn
   - **Cuisine:** Ảnh zoom-in nhẹ + text fade-in từ dưới
   - **Services:** Icon bounce-in + text slide-in
   - **Blog:** Cards slide-up stagger + image reveal wipe effect
   - **Contact:** Form elements fade-in lần lượt + map slide-in
   - **Footer:** Links fade-in từ dưới
   
   **Animation mặc định cho mọi element:**
   - `fade-up`: Element mờ dần hiện lên từ dưới (translateY: 40px → 0, opacity: 0 → 1)
   - `fade-left` / `fade-right`: Slide từ trái/phải
   - `scale-in`: Phóng to từ nhỏ (scale: 0.8 → 1)
   - `stagger`: Delay tuần tự giữa các child elements (0.1s mỗi item)
   
   **Cài đặt animation:**
   - Duration: 0.6s – 1s
   - Easing: `cubic-bezier(0.25, 0.46, 0.45, 0.94)` (ease-out mềm mại)
   - Threshold: 0.15 – 0.3 (trigger khi 15-30% element visible)
   - Chỉ animate 1 lần (không lặp lại khi scroll ngược)
   
   **Các hiệu ứng bổ sung:**
   - Smooth page transitions
   - Cursor custom (tuỳ chọn) phù hợp chủ đề biển
   - Hover animations mượt mà trên tất cả interactive elements
   - Loading animation tinh tế khi trang load
   - Text reveal animation cho headings khi scroll đến
   - Parallax scrolling trên hero và giữa các section

6. **Navigation**
   - Menu dạng artistic/scattered layout (như reference) HOẶC fullscreen overlay menu
   - Các menu item được đặt ở vị trí sáng tạo, không theo hàng ngang truyền thống
   - Hamburger menu trên mobile chuyển thành fullscreen overlay
   - Social links ở góc phải trên (Email, Facebook, Instagram, YouTube)
   - Logo/Tên website ở vị trí nổi bật

---

## 📐 Cấu Trúc Website — Các Sections/Pages

### Trang chủ (Home / Landing Page)

1. **Hero Section**
   - Background: hình ảnh panorama Vịnh Hạ Long hoặc video ngắn
   - Typography lớn: "VỊNH HẠ LONG" hoặc "DISCOVER HẠ LONG" với font serif cỡ cực lớn
   - Tagline nhỏ bằng font handwriting: "Di sản thiên nhiên thế giới"
   - Hiệu ứng parallax và scroll indicator
   - CTA button tinh tế: "Khám phá ngay"

2. **Giới thiệu (About Section)**
   - Layout 2 cột phi đối xứng: text bên trái, ảnh rotated bên phải
   - Tiêu đề lớn: "VỀ HẠ LONG"
   - Mô tả ngắn gọn về Vịnh Hạ Long, lịch sử, ý nghĩa UNESCO
   - Các con số ấn tượng (stats): 1,969 hòn đảo, 2 lần UNESCO công nhận, v.v.
   - Ảnh minh họa xoay nhẹ với shadow

3. **Cảnh Đẹp Nổi Bật (Highlights / Gallery)**
   - Grid layout phi đối xứng với các card hình ảnh xoay nhẹ (giống reference)
   - Mỗi card: ảnh cảnh đẹp + tên địa danh + mô tả ngắn
   - Các địa danh: Hang Sửng Sốt, Đảo Ti Tốp, Hang Đầu Gỗ, Hòn Gà Chọi, Bãi Cháy, v.v.
   - Hover effect: straighten rotation + scale + reveal description
   - Có thể click để xem chi tiết

4. **Du Thuyền & Tour (Cruise & Tours)**
   - Giới thiệu các loại du thuyền và tour phổ biến
   - Card design sang trọng với ảnh, tên tour, thời gian, giá tham khảo
   - Layout dạng horizontal scroll hoặc masonry grid
   - CTA: "Đặt tour ngay" hoặc "Xem chi tiết"

5. **Trải Nghiệm (Experiences)**
   - Các hoạt động: chèo kayak, tắm biển, leo núi, thăm làng chài, câu mực đêm
   - Icon hoặc illustration kèm mô tả ngắn
   - Layout dạng bento grid hoặc scattered cards

6. **Ẩm Thực (Cuisine)**
   - Giới thiệu đặc sản Quảng Ninh: chả mực, hàu nướng, sá sùng, bánh gật gù
   - Ảnh món ăn đẹp, layout dạng magazine

7. **Dịch Vụ (Services)**
   - Khách sạn & Resort
   - Cho thuê xe
   - Hướng dẫn viên
   - Vé tham quan
   - Mỗi dịch vụ có icon, mô tả ngắn, CTA liên hệ

8. **Blog / Tin Tức Du Lịch**
   - Bài viết chia sẻ kinh nghiệm, tips du lịch Hạ Long
   - Layout dạng editorial card grid

9. **Liên Hệ (Contact)**
   - Form liên hệ đơn giản, đẹp
   - Bản đồ Google Maps nhúng
   - **Hotline nổi bật:** 0829 77 9999 (font lớn, màu accent, có icon điện thoại)
   - Thông tin công ty: Helios Company Ltd — Bất động sản · Du lịch · Nghỉ dưỡng
   - Email, địa chỉ văn phòng
   - Social media links

10. **Footer**
    - Links nhanh đến các section
    - Social media icons
    - Copyright
    - Thiết kế tối giản, thanh lịch

---

## 🛠 Công Nghệ Sử Dụng

### Core Stack
- **HTML5** — Semantic markup, SEO-friendly
- **CSS3 (Vanilla)** — Không dùng framework CSS, toàn quyền kiểm soát thiết kế
- **JavaScript (Vanilla)** — Logic, animations, interactions

### CSS Techniques
- CSS Grid & Flexbox cho layout
- CSS Custom Properties (variables) cho design tokens
- CSS Transforms (rotate, scale, translate) cho card effects
- CSS Transitions & Animations cho micro-interactions
- CSS Clip-path cho hình dạng ảnh sáng tạo
- Media queries cho responsive design
- `clamp()` cho fluid typography

### JavaScript Features
- Intersection Observer API cho scroll animations
- Smooth scrolling
- Lazy loading images
- Mobile menu toggle
- Image gallery/lightbox (nếu cần)
- Parallax scrolling effect

### Fonts (Google Fonts)
```html
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;0,900;1,400&family=Inter:wght@300;400;500;600&family=Dancing+Script:wght@400;700&family=Be+Vietnam+Pro:wght@300;400;500;600&display=swap" rel="stylesheet">
```

### Cấu trúc thư mục
```
Website test/
├── index.html              # Trang chủ (single-page hoặc multi-page)
├── index.css               # Stylesheet chính
├── index.js                # JavaScript chính
├── assets/
│   ├── images/             # Hình ảnh cảnh đẹp Hạ Long (được generate)
│   │   ├── hero/           # Ảnh hero section
│   │   ├── gallery/        # Ảnh gallery cảnh đẹp
│   │   ├── cuisine/        # Ảnh ẩm thực
│   │   ├── services/       # Ảnh dịch vụ
│   │   └── icons/          # Icons và decorative elements
│   └── fonts/              # Custom fonts (nếu cần local)
├── claude.md               # File hướng dẫn dự án (file này)
└── www.meech213.com_.png   # Reference design
```

---

## 📱 Responsive Design & Mobile Friendly — ⚠️ ƯU TIÊN CAO

> **YÊU CẦU BẮT BUỘC:** Website PHẢI hoạt động hoàn hảo trên mobile. Phần lớn khách du lịch truy cập bằng điện thoại, nên trải nghiệm mobile phải được ưu tiên ngang hàng với desktop.

### Breakpoints
- **Desktop:** 1200px+ — Full editorial layout, ảnh xoay, typography lớn
- **Tablet:** 768px–1199px — Giảm rotation, thu gọn grid, giữ aesthetic
- **Mobile:** <768px — Single column, menu hamburger, typography thu nhỏ nhưng vẫn đậm
- **Small Mobile:** <375px — Đảm bảo không bị vỡ layout trên màn hình nhỏ

### Nguyên tắc Mobile-First
- **Mobile-first coding approach** — CSS viết cho mobile trước, dùng `min-width` media queries mở rộng lên
- Ảnh xoay (rotated) giảm hoặc bỏ trên mobile để tối ưu space
- Navigation chuyển thành fullscreen overlay trên mobile với animation mượt
- Typography sử dụng `clamp()` để fluid scaling — không bao giờ quá nhỏ để đọc
- Touch-friendly: tất cả interactive elements tối thiểu **48x48px** tap target
- **Hotline 0829 77 9999** phải là link `tel:` có thể bấm gọi trực tiếp trên mobile
- **Sticky CTA** trên mobile: nút "Gọi ngay" hoặc "Liên hệ" cố định ở bottom
- Không horizontal scroll — tất cả content phải fit trong viewport width
- Images responsive với `srcset` hoặc `max-width: 100%`
- Font size tối thiểu 16px cho body text (tránh zoom tự động trên iOS)
- Form inputs có `font-size: 16px` trở lên (tránh zoom trên iOS Safari)
- Scroll animations vẫn hoạt động trên mobile nhưng giảm complexity nếu cần
- Swipe gestures cho gallery/carousel trên mobile
- **Test trên:** iPhone SE, iPhone 14/15, Samsung Galaxy S series, iPad

---

## 🔍 SEO & Performance

### SEO
- Title tag mô tả rõ ràng: "Hạ Long Discovery — Khám phá Vịnh Hạ Long, Quảng Ninh"
- Meta description hấp dẫn
- Heading hierarchy đúng chuẩn (1 `<h1>` duy nhất)
- Semantic HTML5 elements (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`)
- Alt text cho tất cả hình ảnh
- Open Graph meta tags cho social sharing
- Structured data (Schema.org) cho TouristDestination

### Performance
- Lazy loading images với `loading="lazy"`
- Ảnh tối ưu kích thước (WebP nếu có thể)
- CSS và JS minified cho production
- Preload critical fonts
- Giảm thiểu layout shift (CLS)

---

## ✍️ Tone & Content Voice

- **Ngôn ngữ:** Trữ tình, gợi cảm xúc nhưng không quá hoa mỹ
- **Giọng điệu:** Sang trọng, chuyên nghiệp, mời gọi
- **Keywords:** Vịnh Hạ Long, du lịch Hạ Long, Quảng Ninh, UNESCO, du thuyền Hạ Long, hang động Hạ Long
- **CTA:** Rõ ràng nhưng tinh tế, không aggressive

---

## 🎯 Checklist Khi Build

- [ ] Setup cấu trúc HTML semantic
- [ ] Thiết lập CSS design system (variables, reset, base styles)
- [ ] Implement hero section với parallax
- [ ] Build navigation dạng artistic/scattered
- [ ] Tạo gallery section với rotated cards
- [ ] Implement scroll animations
- [ ] Generate hình ảnh cho các section
- [ ] Build responsive cho tất cả breakpoints
- [ ] Tối ưu SEO (meta tags, semantic HTML, alt texts)
- [ ] Test performance và accessibility
- [ ] Cross-browser testing

---

## ⚠️ Lưu Ý Quan Trọng

1. **KHÔNG dùng placeholder images** — Sử dụng tool generate_image để tạo ảnh thực tế
2. **KHÔNG dùng design đơn giản** — Website phải WOW ngay từ cái nhìn đầu tiên
3. **Giữ phong cách editorial** — Mọi element đều phải mang tính nghệ thuật, magazine-like
4. **Typography là hero** — Font size lớn, bold, tạo impact mạnh
5. **Hình ảnh là linh hồn** — Ảnh phải đẹp, chất lượng, bố cục sáng tạo
6. **Animation tinh tế** — Không quá nhiều, nhưng phải đủ để tạo cảm giác "alive"
7. **Tối ưu cho mobile** — Phần lớn khách du lịch browse trên điện thoại

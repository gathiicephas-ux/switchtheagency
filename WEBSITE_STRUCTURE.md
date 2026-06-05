# 📐 Switch Events Website - Structure & Layout

## 🗺️ Page Structure

```
┌─────────────────────────────────────────────────┐
│         NAVIGATION BAR (Fixed)                  │
│  Logo | Services | Portfolio | About | Contact │
├─────────────────────────────────────────────────┤
│                                                 │
│           HERO SECTION                          │
│  "Doing Everything Intelligently Well"         │
│  [Professional Event Photo - 9A7A2531.jpg]      │
│  [Explore Services] [View Our Work]             │
│                                                 │
├─────────────────────────────────────────────────┤
│                                                 │
│        SERVICES SECTION (6 Cards)               │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐        │
│  │ Strategic│ │Experiential│ │Production│      │
│  │Events    │ │ Marketing  │ │ & Media   │      │
│  │[Image]   │ │ [Image]    │ │ [Image]   │      │
│  └──────────┘ └──────────┘ └──────────┘        │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐        │
│  │Gifting & │ │ Media &  │ │Digital   │        │
│  │Branding  │ │ PR       │ │Solutions │        │
│  │[Image]   │ │[Image]   │ │[Image]   │        │
│  └──────────┘ └──────────┘ └──────────┘        │
│                                                 │
├─────────────────────────────────────────────────┤
│                                                 │
│       GALLERY SECTION (Masonry)                │
│  ┌──────────────────────┐ ┌──────┐            │
│  │                      │ │Image2│            │
│  │   Featured Image 1   │ ├──────┤            │
│  │   (Large 2x2)        │ │Image3│            │
│  │   9A7A2531.jpg       │ └──────┘            │
│  └──────────────────────┘ ┌──────┐            │
│  ┌────────┐ ┌──────────────────┐             │
│  │Image 4 │ │   Image 5 (Wide) │             │
│  └────────┘ └──────────────────┘             │
│                                                 │
├─────────────────────────────────────────────────┤
│                                                 │
│        PORTFOLIO SECTION (4 Projects)          │
│  ┌──────────────────┐  ┌──────────────────┐  │
│  │Mama Ida Odinga   │  │Microsoft East    │  │
│  │Library Fundraiser│  │Africa Events     │  │
│  │[IMG_4741.jpg]    │  │[9A7A2533(1).jpg] │  │
│  │200M+ Raised      │  │20+ Events        │  │
│  └──────────────────┘  └──────────────────┘  │
│  ┌──────────────────┐  ┌──────────────────┐  │
│  │AA Kenya 100-Year │  │Koroga Festival   │  │
│  │Celebration       │  │- Tatu City       │  │
│  │[IMG_9842.jpg]    │  │[GRAD6785.jpg]    │  │
│  │100 Years         │  │15K+ Attendees    │  │
│  └──────────────────┘  └──────────────────┘  │
│                                                 │
├─────────────────────────────────────────────────┤
│                                                 │
│       STATISTICS SECTION (Gradient Background)│
│  50+ Events Delivered  │  100K+ Attendees     │
│  50+ Brands Partnered  │  10+ Years Experience│
│                                                 │
├─────────────────────────────────────────────────┤
│                                                 │
│         ABOUT SECTION (Who We Are)            │
│  Company mission, values, and approach        │
│  ┌─────────────────────────────────────────┐  │
│  │ Leadership Team:                         │  │
│  │ • Cephas Gathii - Managing Partner      │  │
│  │ • Eric Wachira - Managing Partner       │  │
│  │ • Ken Ouma - Managing Partner           │  │
│  └─────────────────────────────────────────┘  │
│                                                 │
├─────────────────────────────────────────────────┤
│                                                 │
│        CONTACT SECTION                         │
│  ┌──────────────────┐  ┌──────────────────┐  │
│  │ Contact Form     │  │Contact Details   │  │
│  │ • Name           │  │ • Phone          │  │
│  │ • Email          │  │ • Email          │  │
│  │ • Service        │  │ • Address        │  │
│  │ • Message        │  │ • Website        │  │
│  └──────────────────┘  └──────────────────┘  │
│                                                 │
├─────────────────────────────────────────────────┤
│                                                 │
│           FOOTER                               │
│  Links | Social Media | Copyright              │
│                                                 │
└─────────────────────────────────────────────────┘
```

---

## 🎯 Image Placement Map

### **1. Hero Section**
- **Location**: Top of page, below navigation
- **Image**: `9A7A2531.jpg`
- **Purpose**: Showcase professional event production quality
- **Size**: Full width, 400px height on desktop
- **Effect**: Hover zoom animation (scale 1.05)
- **Text Overlay**: None (clean image display)

### **2. Services Section** (6 cards)

| Service | Image | Size |
|---------|-------|------|
| Strategic Events | IMG_4741.jpg | 160px height |
| Experiential Marketing | IMG_9842.jpg | 160px height |
| Production & Media | 9A7A2531.jpg | 160px height |
| Gifting & Branding | 9A7A2533(1).jpg | 160px height |
| Media & PR | 9A7A2536.jpg | 160px height |
| Digital Solutions | GRAD6785.jpg | 160px height |

**Effects**: Hover zoom (1.10x), smooth 500ms transition

### **3. Gallery Section** (NEW - Masonry Layout)

**Grid Layout**: 3 columns on desktop, 1 on mobile
**Row Height**: 300px per row

| Position | Image | Size |
|----------|-------|------|
| Featured (Top Left) | 9A7A2531.jpg | 2 columns × 2 rows |
| Top Right | IMG_9842.jpg | 1 column |
| Middle Right | IMG_4741.jpg | 1 column |
| Middle Center | 9A7A2536.jpg | 1 column |
| Bottom Left | GRAD6785.jpg | 1 column |
| Bottom Center | 9A7A2665.jpg | 2 columns |

**Effects**: Hover zoom (1.05x), smooth 500ms transition, shadow effect

### **4. Portfolio Section** (4 projects)

| Project | Image | Overlay |
|---------|-------|---------|
| Mama Ida Odinga | IMG_4741.jpg | 200M+ (gradient overlay) |
| Microsoft East Africa | 9A7A2533(1).jpg | 20+ (gradient overlay) |
| AA Kenya 100 Years | IMG_9842.jpg | 100 (gradient overlay) |
| Koroga Festival | GRAD6785.jpg | 15K+ (gradient overlay) |

**Effects**:
- Gradient overlay (black to transparent)
- Hover zoom (1.10x)
- Large stats text over image
- 500ms smooth transition

---

## 🎨 Design Elements

### Typography
- **Main Heading**: 48-60px, Poppins Bold
- **Section Heading**: 36-48px, Poppins Bold
- **Card Heading**: 20-24px, Poppins SemiBold
- **Body Text**: 16px, Open Sans Regular
- **Small Text**: 14px, Open Sans Light

### Colors Used
- **Primary**: #7C3AED (Purple)
- **Secondary**: #EC4899 (Pink)
- **Accent**: #F97316 (Orange)
- **Text**: #4C1D95 (Dark Purple)
- **Muted**: #666666 (Dark Gray)
- **Background**: #FFFFFF (White)
- **Section BG**: #F9F5FF (Light Purple)
- **Dark Section**: #F97316 to #EC4899 gradient

### Spacing
- **Section Padding**: 80px top/bottom
- **Container Max-Width**: 1152px (6xl)
- **Card Gap**: 32px
- **Inner Padding**: 24-32px
- **Mobile Padding**: 16px sides

---

## 📱 Responsive Breakpoints

### Mobile (375px - 640px)
- Single column layout
- Hero: 250px image height
- Cards: Full width
- Gallery: Single column masonry
- Portfolio: Stacked vertically
- Font sizes: 14-32px

### Tablet (641px - 1024px)
- 2 columns for cards
- Hero: 300px image height
- Gallery: 2-3 columns
- Portfolio: 2x2 grid
- Font sizes: 16-40px

### Desktop (1025px+)
- 3 columns for cards
- Hero: 400px+ image height
- Gallery: Dynamic masonry
- Portfolio: 2x2 grid
- Font sizes: 16-48px

---

## 🔄 Hover Effects

### Image Hover
- Scale: 1.05 - 1.10x
- Duration: 500ms
- Timing: ease-out
- Shadow: Enhanced on cards

### Button Hover
- Color shift: lighter/darker
- Duration: 200ms
- Outline: Focus ring for accessibility

### Link Hover
- Color: #7C3AED (purple)
- Duration: 200ms
- Underline: Optional

---

## ✅ Quality Checklist

- [x] All images optimized for web
- [x] Alt text on all images (accessibility)
- [x] Responsive image containers
- [x] Proper image sizing (no distortion)
- [x] Fast loading (local images)
- [x] Mobile-first design
- [x] Touch-friendly targets (44px minimum)
- [x] Smooth animations
- [x] SEO friendly structure
- [x] Accessibility compliant (WCAG)

---

## 📊 File Sizes

| File | Size | Notes |
|------|------|-------|
| index.html | 35 KB | Includes all CSS & structure |
| 9A7A2531.jpg | ~800 KB | Professional event photo |
| IMG_9842.jpg | ~600 KB | Elegant table setup |
| Other images | ~500-700 KB | Optimized for web |
| **Total** | **~50 MB** | All 34 images included |

---

**Last Updated**: June 5, 2026
**Website Version**: 1.0
**Status**: Production Ready ✅

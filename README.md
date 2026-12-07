# Sarfaraz & Fathima — Wedding Invitation Website

A premium, luxury Muslim wedding invitation website built with pure HTML5, CSS3, and Vanilla JavaScript.

## Structure

```
WeddingInvitation/
├── index.html              # Main HTML file
├── css/
│   ├── style.css           # Main styles, variables, sections
│   ├── responsive.css      # Media queries (320px → 1440px+)
│   └── animations.css      # AOS-like scroll animations, keyframes
├── js/
│   ├── main.js             # Loading screen, nav, init
│   ├── countdown.js        # Live countdown to 21 Dec 2026
│   └── animations.js       # Scroll reveal, parallax, smooth scroll
├── assets/
│   ├── images/
│   │   ├── couple.png      # Couple photo (hero)
│   │   └── hero-bg.png     # Background texture
│   └── icons/
└── README.md
```

## Couple Details

- **Groom:** Sarfaraz Ali G.S, S/o Ameer Ali AGC & Khadeeja GS (grandson of Late Kunnath Ameer Ali & Late AP Ahmed Haji), GS House, Near Post Office, Padne
- **Bride:** Fathima Ap, D/o Jafar K & Sameera Ap, Grand D/o - MT Abdul Kadher Hajji & S Asainar Hajji, Fathima’s, Mettammal

## Events

| Event              | Date                              | Time                | Venue                              |
|--------------------|-----------------------------------|---------------------|------------------------------------|
| Wedding Reception  | Monday, 21 Dec 2026 (12 Rajab 1448) | 11:30 AM – 2:30 PM  | MTP Convention Center, Trikkaripur |

## Colors

| Token    | Value     |
|----------|-----------|
| Cream    | `#F8F4ED` |
| Green    | `#2E5D50` |
| Gold     | `#C8A96A` |

## Fonts

- **Script (names):** Great Vibes
- **Serif (headings):** Playfair Display
- **Content (body):** Cormorant Garamond / Lato
- **Arabic:** Amiri

## Features

- ✅ Luxury loading screen
- ✅ Hero with parallax & entrance animations
- ✅ Live countdown to the Wedding Reception
- ✅ Groom & Bride section
- ✅ Parents section
- ✅ Events with Google Maps links
- ✅ Love Story timeline
- ✅ Quote section (Quran verse)
- ✅ Gallery
- ✅ RSVP form
- ✅ Scroll-reveal animations
- ✅ Fully responsive (320px → 1440px+)
- ✅ SEO meta tags & Open Graph
- ✅ Accessible HTML structure


## TODO before going live

- **Couple photo:** `assets/images/couple.png` (gate + Blessed Couple frame) and `assets/images/og-image.png` are
  currently a clean placeholder backdrop with no people. Replace `couple.png` with the new couple's photo
  (same 1535×1024 size) and re-export `og-image.jpg` / `og-image.png` (1200×630) if you want the photo in link previews.
- **Domain:** `og:url`, `og:image`, `twitter:image` and `canonical` in `index.html` use `https://sarfaraz-fathima.vercel.app/`.
  Change to the real domain after deploying.
- **Map link:** the venue buttons use a Google Maps search link; swap in the exact location URL when available.

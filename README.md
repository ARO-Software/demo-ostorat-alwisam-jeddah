# اسطورة الوسام — Ostorat Al Wisam

Demo website for **اسطورة الوسام (Ostorat Al Wisam)** — gold & jewellery store in Bani Malik (Mishrifah), Jeddah, Saudi Arabia.

| | |
|---|---|
| **Business** | اسطورة الوسام للذهب والمجوهرات |
| **Type** | Jewelry store |
| **pitch_type** | `site` |
| **Build date** | 2026-07-24 |
| **Demo URL** | https://aro-software.github.io/demo-ostorat-alwisam-jeddah/ |
| **Rating** | 4.8 ★ · 133 reviews |
| **Location** | Al Makarunah Rd, Mishrifah (Bani Malik), Jeddah 23336, KSA |

## About the build
Single-page, static demo — Arabic-first, full RTL (`<html lang="ar" dir="rtl">`), mobile-first.
Art direction: **"Legend of the Medal" (أسطورة الوسام)** — deep royal blue + medal gold, with a
generated award-medallion signature motif (logotype emblem, rating badge, dividers) grounded in the
store's real deep-blue-and-gold signage.

- **Fonts:** Aref Ruqaa (ceremonial display) + Tajawal (body/UI), via Google Fonts CDN.
- **Sections:** hero · نبذة · المجموعات (ذهب ٢١/١٨، أطقم، مصوغات، هدايا) · المعرض · ساعات العمل والموقع (Google Maps `<iframe>` + directions) · تواصل معنا.
- **CTAs:** WhatsApp → `https://wa.me/966543036641`, phone → `tel:+966543036641`, directions → `maps_url`.
- **Photos:** 5 real photos of the store in `assets/` (storefront, showroom, bangles, rings, display case). No hotlinking.
- **Motion:** IntersectionObserver scroll-reveal, condensing sticky header, medallion shimmer, gallery zoom — all `transform`/`opacity`, `prefers-reduced-motion` respected.
- No trackers, no backend. Footer: **Demo by ARO Solutions**.

## Files
- `index.html` — the site (inline CSS/JS)
- `assets/photo-1.jpg … photo-5.jpg` — real store photos

Built by [ARO Solutions](https://www.aro.solutions).

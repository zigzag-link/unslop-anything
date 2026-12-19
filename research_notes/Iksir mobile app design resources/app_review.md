# Iksir web app review (live site)

Scope: the live web app at https://iksir.zigzag.com.de/ (fetched 2026-12-19 with browser-like headers). Only the live site was read. Rendered screens were not captured in a browser, so screen descriptions come from the markup and the view code in the bundle, not from screenshots.

## Product: what the app does for pharmacy students and graduates

### Takeaway
Iksir is a free-to-read, Arabic-first pharmacology study library organised by body system, with short written explainers, case-style "in the pharmacy" framing, inline quizzes, and a review tab. It describes itself as a study tool, not diagnosis or treatment.

### Cited Findings
- Page title "إكسير · Iksir · شروح فارماكولوجي بالعربي"; meta description: a library of Arabic pharmacology explainers split by body system, searchable by disease or drug name, with a written summary, full explainer and quick questions — [homepage](https://iksir.zigzag.com.de/)
- Footer: "إكسير أداة للمذاكرة، مش تشخيص ولا وصف علاج" (a study tool, not diagnosis or treatment prescribing) and credit "Mahdy × Zigzag" — [homepage](https://iksir.zigzag.com.de/)
- Content: 146 topic files in the bundle (cardio 22, infect 20, neuro 16, cosmetics 13, endocrine 11, pain 11, gi 9, women 9, gu 7, resp 7, derm 6, vitamins 6, liver_kidney_immune 5, basics 4). Each topic carries: a one-line idea, a "حالة في الصيدلية" (pharmacy case) block, optional details, six structured block types, and a source list with licence and access date — [bundle, `const TOPICS`](https://iksir.zigzag.com.de/)
- Topic sources cite primary/authoritative bodies in the bundle (FDA, DailyMed, MedlinePlus, CDC, NICE, WHO, IntechOpen, AAD, PMC, ICHD-3). These appear as citation metadata; only `notes/` files are fetched at runtime — [bundle](https://iksir.zigzag.com.de/)
- Lecture library: 129 lectures in 16 groups (General Pharmacology 6, ANS 12, Autacoids 5, CVS 13, CNS 19, NSAIDs & haematopoietic 2, Bone & Joint 4, GI 7, GU 5, Respiratory 4, Chemotherapy & anti-infectives 22, Immune 2, Endocrine 9, Gynaecology 5, Liver & Kidney 6, Dermatology 8). Each lecture has an 11-character ID and a duration; a matching written note exists for 86 lectures — [index](https://iksir.zigzag.com.de/notes/index.json), [sample note 002](https://iksir.zigzag.com.de/notes/002.md)
- Sample note structure: Arabic headings with English medical terms in parentheses, bullet points, and numbered sub-lists (e.g. ADME definition) — [002.md](https://iksir.zigzag.com.de/notes/002.md)
- Sources are cited inline by marker, e.g. `[s1]`, rendered as a small superscript "1" with a hidden "مصدر" label — [bundle, `IksirBlocks`](https://iksir.zigzag.com.de/)
- Each topic has a `reviewer: true` flag and `status: approved` in the bundle data (all 146). Study cards carry `reviewed` true for 11 and false for 4 — [bundle](https://iksir.zigzag.com.de/)

### Inferences
- The product is a content-first study library with a light progress layer, not a clinical reference tool. The clinical text is dense (dosing, contraindications, monitoring), so the mobile build must keep the same "study tool" disclaimer and source-citation pattern.
- The "Plus" tier (إكسير بلس, `plus` access tag) is a paid-layer concept. No payment SDK, auth host or account endpoint appears in the bundle, so the paywall is either not live or handled outside this page.

### Gaps
- No runtime API calls exist beyond `notes/` (two `fetch` calls in the bundle), so I could not test data freshness or account features.
- Whether the lecture 11-character IDs are YouTube video IDs is not confirmed: the bundle contains no `youtube` string, and I did not find the code that uses them.

## Screens and sections, and which become mobile screens

### Takeaway
The site has four bottom tabs plus a few overlays and routes. Six screens map cleanly to mobile: Home, Library, Topic reader, Lecture-note reader, Review, Saved; Search, Appearance and Install are overlays. Five tool sections are marked "soon" and one topic (quick course) is "soon".

### Cited Findings
- Bottom floating pill nav with four tabs, fixed at `bottom: calc(14px + safe-area)`, width `min(100% − 28px, 440px)`, active tab filled with the accent: الرئيسية (Home), المراجعة (Review), المفضلة (Saved), المكتبة (Library) — [CSS and `const TABS`](https://iksir.zigzag.com.de/)
- Header: brand mark, search field ("دوّر باسم مرض أو دواء، عربي أو إنجليزي"), and an "المظهر" (appearance) sheet with language (AR/EN), theme (5 options), and reading font (Readex Pro or Noto Naskh Arabic) — [homepage](https://iksir.zigzag.com.de/)
- Home hero: section count, "خلّصت X من Y" progress, a course map of one dot per lecture, and a "next" lecture card — [homepage](https://iksir.zigzag.com.de/)
- Home sections: 5 tool entries (دليل الأدوية drug directory, جرعات المضادات الحيوية antibiotic dosing, OTC, فئات خاصة special populations (plus), أسئلة الإنترفيو interview) all `status: soon`; 14 topic sections `ready` and one (كورس سريع quick course) `soon` — [bundle, `const HOME`](https://iksir.zigzag.com.de/)
- Routes by hash: `#home`, `#study`, `#favorites`, `#curriculum`, `#plus` (only when plus mode is not hidden), `#s-<section>`, `#t-<topic id>` (topic reader), `#read-<NNN>` (lecture-note reader) — [bundle, `VIEWS`, `location.hash` handlers](https://iksir.zigzag.com.de/)
- Library view: 16 collapsible body-system `<details>` blocks; each row shows number, Arabic and English name, lecture range, and a per-lecture progress "pill" strip (26×12 px pill; half accent, half amber when done) — [bundle, `VIEWS.curriculum`](https://iksir.zigzag.com.de/)
- Topic reader: sections for idea, case, details, six blocks, sources; a table-of-contents that sits in the header on desktop and slides away on phones while reading — [bundle](https://iksir.zigzag.com.de/)
- Block types (`IksirBlocks`): `steps`, `compare`, `alert`, `drug`, `quiz`, `curve`. The `curve` block is an interactive concentration-time SVG with two native range sliders and an `aria-live` text alternative (`liveParse`). The deployed build has `PLUS_MODE = "open"`, so details and live curves are shown; the code also supports `teaser` and `hidden` — [bundle, `IksirBlocks`, `PLUS_MODE`](https://iksir.zigzag.com.de/)
- Review tab: quick study cards (title, body, hint, question, answer, `reviewed` flag) and a `studyLog`; the spaced-review hook is marked "phase 2" in code — [bundle, `STUDY_CARDS`](https://iksir.zigzag.com.de/)
- Saved tab: bookmarks ("المفضلة") and "اتشافت" (completed) marks, stored on device only — [homepage footer](https://iksir.zigzag.com.de/)
- Search: client-side over titles, English names, groups, and study cards; Arabic normalisation strips diacritics and tatweel and unifies أ/إ/آ→ا, ة→ه, ى→ي — [bundle, `norm`](https://iksir.zigzag.com.de/)
- Install hint: a bottom banner (inline-start/end, 18px radius) for iOS Safari add-to-home-screen steps and an Android `beforeinstallprompt` button — [homepage](https://iksir.zigzag.com.de/)

### Inferences
- Mobile screen set: Home; Library (with section drill-down via `#s-`); Topic reader; Lecture-note reader; Review; Saved; Search; Appearance/settings; Plus (paid layer); and onboarding (absent on web).
- The bottom pill nav should carry over almost directly to a native tab bar.

### Gaps
- Rendered layout of each screen was not captured (no browser run). Spacing, card sizes and motion are inferred from CSS only.

## Brand colours and typography

### Takeaway
The default theme is a deep navy with an electric-teal accent, matching the brief (#071A33 / #00E5BE). The header logo uses a different gradient from the app icon, so the mobile build should pick one.

### Cited Findings
- Default ("إكسير · كحلي", navy) tokens: paper `#071A33`, surface `#0E2544`, ink `#EAF6FF`, muted `#9DB3CE`, line `#21406A`, foil `#15304F`, accent `#00E5BE`, accent-ink `#031512`, accent-2 `#2B7BFF`, amber `#FFC46B`, amber-soft `#3A2D12`; accent gradient `linear-gradient(135deg,#00E5BE,#2B7BFF)` — [CSS `:root`](https://iksir.zigzag.com.de/)
- Light/emerald theme: paper `#ECF1ED`, surface `#FAFCFA`, ink `#10231E`, accent `#0A6B52`, amber `#925609` — [CSS `[data-theme="light"]`](https://iksir.zigzag.com.de/)
- Dark/emerald theme: paper `#0B1513`, surface `#121F1C`, ink `#E6EFEA`, accent `#45C79C`, amber `#EDAB4A` — [CSS `[data-theme="dark"]`](https://iksir.zigzag.com.de/)
- Blue medical theme: paper `#EEF3FA`, accent `#2B5FA8`; sand theme: paper `#F3F0E8`, accent `#35685A` — [CSS](https://iksir.zigzag.com.de/)
- Manifest and PWA theme colour: `#071A33` for both `theme_color` and `background_color` — [manifest](https://iksir.zigzag.com.de/manifest.webmanifest); `<meta name="theme-color" content="#071A33">` — [homepage](https://iksir.zigzag.com.de/)
- Logo mark in the header: gradient `#00C2A8 → #1F63F0` with navy `#071A33` inner drop. App icon (`icon.svg`, 512 px, rounded 112 px rect on `#071A33`): gradient `#00E5BE → #2B7BFF` with white inner drop — [homepage](https://iksir.zigzag.com.de/), [icon.svg](https://iksir.zigzag.com.de/icon.svg)
- Fonts: **Readex Pro** (default, display and body; three self-hosted woff2 subsets: arabic, latin-ext, latin; weight 400–700; OFL licence file included) and **Noto Naskh Arabic** (reading option "book"; six woff2 subsets incl. math and symbols; OFL included). Fallbacks: 'Segoe UI', Tahoma, sans-serif — [fonts.css](https://iksir.zigzag.com.de/assets/fonts/fonts.css), [sw.js precache list](https://iksir.zigzag.com.de/sw.js)
- Type scale in use: body 16.5 px / 1.75; section heading 17 px bold; small text 12–14.5 px; `font-display: swap` — [CSS](https://iksir.zigzag.com.de/)
- Radii: card 20 px (`--radius`), chips and pills 999 px, tiles 14–16 px, quiz 14–16 px — [CSS](https://iksir.zigzag.com.de/)
- Shadow: `0 12px 28px -16px rgba(0,0,0,.75)` on dark themes — [CSS](https://iksir.zigzag.com.de/)

### Inferences
- A ready-made mobile palette: use the default `:root` tokens for dark, and the light tokens for light mode. The accent-2 blue `#2B7BFF` is used only in the gradient.
- Both logo variants are close but not identical. Pick one (the `icon.svg` pair is more consistent with the brand hex values).

### Gaps
- Contrast of each pair was not checked by me. The CSS comment says every pair is checked by `tools/check_contrast.py`, which is not in the public site.

## Icon style, illustration style, imagery and motion

### Takeaway
The site has no raster illustrations and no body-system drawings. Icons are hand-written inline SVG paths in two styles: outline strokes for section and tool tiles, and small filled glyphs in the header and controls. Motion is small and short (0.2–0.5 s), with a global reduced-motion kill switch.

### Cited Findings
- Icon paths are inline `<svg>` with `viewBox` 16, 20 or 24; stroke widths in use range 1–3 with round caps and joins (for example the install icon: 2 px stroke, round caps) — [homepage](https://iksir.zigzag.com.de/), [bundle `const I`](https://iksir.zigzag.com.de/)
- Section and tool tiles each carry an array of SVG path strings (e.g. the drug-directory tile has four paths drawing an open book; the cardio tile is a single heart outline) — [bundle, `const HOME`](https://iksir.zigzag.com.de/)
- Header and control glyphs are filled (search magnifier on 20×20, play triangle on 12×12, check on 16×16, star on 16×16) — [bundle `const I`](https://iksir.zigzag.com.de/)
- Illustrations: none found in markup (no `<img>` in the body; the only raster files are icons). The only drawn figures are the logo, progress dots, the section pill strip, and the live PK curve SVG — [homepage](https://iksir.zigzag.com.de/)
- Brand imagery: the logo's curved arc with an inner drop, repeated as the app icon and as the footer signature (a zig-zag mark: `M1 9 6-6 5 5 6-6 5 5 6-5` in 30×12) — [homepage](https://iksir.zigzag.com.de/)
- Keyframes: `tp-rise` (0.4–0.5 s), `tile-in` (0.42 s, from opacity 0, translateY 10 px and scale .97), `vb-in` (0.22 s), `flash`, `rd-rise` — [CSS](https://iksir.zigzag.com.de/)
- Motion tokens: `--dur: .24s`, `--ease: cubic-bezier(.22,.61,.36,1)`, `--press: .96` (press scale token) — [CSS `:root`](https://iksir.zigzag.com.de/)
- Transitions: `transform` plus `border-color` and `background-color` at 0.15–0.24 s on tiles and buttons; `animation-delay` appears four times in the CSS — [CSS](https://iksir.zigzag.com.de/)
- Reduced motion: `@media (prefers-reduced-motion: reduce){*{transition:none!important;animation:none!important}}`, and smooth scrolling falls back to `auto` — [CSS](https://iksir.zigzag.com.de/), [bundle `smooth()`](https://iksir.zigzag.com.de/)
- Pointer and touch: `@media (pointer:coarse)` and `(max-width:560px)` rules; the phone bar hides while reading — [CSS](https://iksir.zigzag.com.de/)

### Inferences
- No Lottie, Framer Motion, GSAP or View Transitions are used. Motion is CSS-only.
- Staggered card reveals are likely through the `animation-delay` rules, but I did not confirm the per-item delay pattern.
- No loader, progress-badge or completion celebration animation was found (no "confetti" or "celebrat" strings; the course dots are static fills).

### Gaps
- I did not verify the press feedback or the stagger pattern in a running page.

## Arabic, RTL and dark mode

### Takeaway
The site is Arabic-first and RTL by default, with logical CSS properties throughout, a language switch to English that flips direction, and five colour themes. The default theme is dark navy, not a light theme with a dark option.

### Cited Findings
- `<html lang="ar" dir="rtl">`; language select (العربية / English) flips `dir` to `ltr` and `lang` to `en` at load and on change — [homepage](https://iksir.zigzag.com.de/), [bundle](https://iksir.zigzag.com.de/)
- Latin text inside Arabic is wrapped in `<bdi lang="en">` by the block renderer, so drug and medical names keep their place inside RTL lines — [bundle, `IksirBlocks.rich`](https://iksir.zigzag.com.de/)
- CSS uses 51 logical properties (`inset-inline`, `margin-inline`, `padding-inline`, `border-inline`) and 4 physical `left`/`right` declarations — [CSS](https://iksir.zigzag.com.de/)
- Dark mode: the default theme is navy with `color-scheme: dark`; the appearance menu offers light/emerald, dark/emerald, blue, and sand; the choice is stored locally under key `pharmlib.v1` — [homepage](https://iksir.zigzag.com.de/), [bundle](https://iksir.zigzag.com.de/)
- The "system" option label reads "إكسير · كحلي (الافتراضي)" (navy, default). I did not find a `prefers-color-scheme` rule, so OS-level dark mode is not followed by default (not fully checked) — [homepage](https://iksir.zigzag.com.de/)
- Viewport: `viewport-fit=cover`, safe-area `env()` insets on the nav and header — [homepage](https://iksir.zigzag.com.de/)

### Inferences
- Dark is the brand default. A mobile build should follow the same: dark navy by default, with the light emerald theme as the alternative.

### Gaps
- Arabic-Indic vs Western numerals were not checked in rendered output.

## Front-end technology (inferred from the page, linked CSS and JS)

### Takeaway
A single-file vanilla HTML/CSS/JS app: no framework runtime, no component library, no animation library. It is a static build with a service worker, deployed on Vercel.

### Cited Findings
- Single HTML response with inline CSS (≈52 KB) and inline JS (≈1.1 MB, one classic script plus one module script); external CSS is only the font stylesheet — [homepage](https://iksir.zigzag.com.de/), [fonts.css](https://iksir.zigzag.com.de/assets/fonts/fonts.css)
- No React, Vue, Tailwind, Framer Motion, GSAP or Lottie strings in the bundle. DOM is built with `createElement` and `innerHTML`-style templates — [bundle](https://iksir.zigzag.com.de/)
- Service worker `sw.js` registered at `./sw.js`; cache name `pharmlib-9c61d2c24e16`; precache list includes the index, manifest, icons, fonts and all note files — [sw.js](https://iksir.zigzag.com.de/sw.js)
- Manifest: `name` "إكسير: شروح فارماكولوجي", `short_name` "إكسير", `display: standalone`, `start_url` `./`, icons 192, 512, maskable 512 and SVG — [manifest](https://iksir.zigzag.com.de/manifest.webmanifest)
- Icons verified 200: `icon.svg`, `icons/favicon-32.png`, `icons/apple-touch-icon.png`, `icons/icon-192.png`, `icons/icon-512.png`, `icons/icon-maskable-512.png` — [icons](https://iksir.zigzag.com.de/icons/icon-512.png)
- `/robots.txt` and `/sitemap.xml` return 404 — [robots](https://iksir.zigzag.com.de/robots.txt), [sitemap](https://iksir.zigzag.com.de/sitemap.xml)
- Server header `Vercel`; `strict-transport-security` set — [homepage response headers](https://iksir.zigzag.com.de/)
- Code comments reference a `build.py` and task numbers, and the page has a `self.claude?.hot` hook and a `claude:search` meta tag — [bundle](https://iksir.zigzag.com.de/)
- Storage: `localStorage` key `pharmlib.v1` for theme, font, language, seen lectures, favourites, last read, study review and log — [bundle](https://iksir.zigzag.com.de/)

### Inferences
- A Python build step inlines CSS and JS into one HTML, then Vercel serves it with a service worker. The `claude:search` meta and `self.claude?.hot` hook suggest the page was produced or hosted in a Claude environment (inference from markup, not confirmed).
- Font files are self-hosted subsets of Google Fonts with OFL licences in the repo (licence text files are listed in the precache).

### Gaps
- No package.json or source map is public, so the build tool and exact versions are unknown.

## Gaps a mobile app would need to fill

### Takeaway
The web app is strong on content and structure but has no accounts, no sync, no notifications, no onboarding, and no real quiz-scoring or spaced repetition. Those are the gaps for a paid, native app.

### Cited Findings
- Progress is device-local only ("علامات «اتشافت» والمفضلة بتتحفظ على الجهاز والمتصفح ده بس") — [homepage footer](https://iksir.zigzag.com.de/)
- No notification, push or permission code (`Notification`, `pushManager` absent from the bundle) — [bundle](https://iksir.zigzag.com.de/)
- No share, clipboard or haptic code (`navigator.share`, `clipboard`, `vibrate` absent) — [bundle](https://iksir.zigzag.com.de/)
- Quiz: inline quiz blocks that reveal an answer; Review cards carry a `reviewed` flag and a `studyReview` store. The spaced-review code is marked "phase 2" — [bundle](https://iksir.zigzag.com.de/)
- Offline: the service worker precaches the shell and notes, so the web app works offline after the first visit — [sw.js](https://iksir.zigzag.com.de/sw.js)

### Inferences
- Needed for mobile: onboarding (the web app has none beyond the install hint), account and sync for progress across devices, a real spaced-repetition scheduler (the `studyReview` hook is the start), quiz scoring and history, study reminders (local notifications), a licence and content-update path (the notes are fetched as files), and a clear paid-tier flow (`plus` access tags exist, no purchase flow).
- Keep the "study tool, not diagnosis or treatment" footer text and the source-marker pattern. The design assets for the app must carry no medical claims.

### Gaps
- Content-update cadence, analytics, crash reporting and any payment provider could not be verified from the public page.
- The live site could not be read in a browser, so behaviour on real devices is unverified.

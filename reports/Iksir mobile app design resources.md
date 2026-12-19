# Iksir mobile app: design resources report

Date: 2026-12-19
Inputs: the three notes in `/home/user/unslop-anything/research_notes/Iksir mobile app design resources/` (`app_review.md`, `ui_kits_templates.md`, `icons_illustrations_motion.md`). No new web research was done for this report. The one new calculation is the WCAG contrast table in the brand section, and it is marked as calculated here.

Labels used below:
- **Licence**: `verified` = the notes read a licence text or a licence statement from a primary page. `unverified` = named or inferred but not read. `unclear` = the notes found no usable licence. `excluded` = not used (reason in the Excluded section).
- **Paid-app use**: `verified`, `unverified`, or `not allowed`, as defined in the brief.

## Short answer

Build the app as an Expo / React Native project on the Obytes `react-native-template-obytes` base (MIT, stated in its README; LICENSE file not read). Use Expo Router, NativeWind and i18next from that base, and apply the web app's default navy tokens (paper `#071A33`, accent `#00E5BE`, accent-2 `#2B7BFF` for gradients only). Keep the site's Readex Pro as the Arabic UI font and Noto Naskh Arabic as the long-read font; both are OFL per the live site, but the licence text has not been read. For icons, use Healthicons (CC0 1.0, verified from the project LICENSE) for medical terms and Tabler Icons (MIT, verified) for UI icons, with one stroke weight. For illustrations, the only verified source is Servier Medical Art (CC BY 4.0 on the library terms): credit it in the app, recolour it to the palette, and state that changes were made. For motion, use react-native-reanimated (MIT, verified) for press feedback, staggered reveals and transitions, and lottie-react-native (Apache-2.0, verified) for loaders, with each LottieFiles file checked one at a time. No paid UI kit is cleared yet: Educa is the best study-app candidate, but its licence terms did not load, so treat it as a layout reference until they are read. No verified source covers receptors, drug mechanisms, cells or molecules beyond Servier, so that artwork needs to be drawn or commissioned, or a further search is needed.

## 1. Templates, UI kits and starter code

No UI kit is cleared for a paid app. The ranking below is by fit; the Paid-app column carries the verification state.

| Rank | Asset | Source | Format | Licence | Attribution needed | Paid-app use | Dark-mode fit | Reason |
|---|---|---|---|---|---|---|---|---|
| 1 | Obytes react-native-template-obytes (starter) | https://github.com/obytes/react-native-template-obytes | Code: Expo Router, NativeWind, Zustand, MMKV, i18next | MIT (stated in README; LICENSE not read) | Yes: keep the MIT copyright and licence notice | verified | Not stated; NativeWind theming makes tokens the main work | Most mature permissive base. Auth flow is included and can be removed if accounts are deferred. No onboarding, tabs, dashboard or RTL. |
| 2 | Expo default template / expo/examples (starter) | https://github.com/expo/examples ; native tabs: https://docs.expo.dev/router/advanced/native-tabs.md | Code: Expo Router; native tabs in `expo-router/native-tabs` (SDK 58+) | MIT (stated on repo; full text not on page) | Yes: keep the MIT notice | verified | Not in notes | Safest baseline for tab navigation. Has no onboarding, dashboard or RTL. |
| 3 | Rootstrap react-native-template (starter) | https://github.com/rootstrap/react-native-template | Code: Expo Router, i18next, Tailwind, react-query, react-hook-form, EAS, GitHub Actions | MIT (stated in README) | Yes: keep the MIT notice | verified | Not mentioned | Solid engineering setup with CI. No screens. Last update not visible. |
| 4 | Educa – Education Mobile App UI Kit (Envato Elements, Pathfinderstd) | https://elements.envato.com/educa-education-mobile-app-ui-kit-figma-Z996ZW9 | Figma (FIG), 45 mobile screens | Envato subscription; listing says "Lifetime commercial license"; full terms did not load | Unknown until terms are read | unverified | Not stated | Closest study-app layout (courses, learning screens). Hold until terms are read. RTL not stated. |
| 5 | PharmaEase – Medicine Mobile App UI Kit (Seju UI/UX, Topmate) | https://topmate.io/seju_ui_ux/1575714 | Figma source, 200+ screens | No licence stated (unclear). Images are from Pexels and Unsplash, which need their own check | Unknown | unverified | Stated (dark and light) | Healthcare visual reference only. Flows are e-commerce, not study. Hold. |
| 6 | Memo Free UI Kit (Olympus, 2021) | https://www.producthunt.com/products/memo-free-ui-kit-on-figma | Figma, two community files | Creator says "You may also use these files in your own projects"; no licence named (unclear). Linked repo github.com/olmps/memo not checked | Unknown | unverified | Not stated | Closest free flashcard-style reference. Paid-app use is not addressed. Hold. |

Starter code notes: the Obytes, Expo and Rootstrap rows are the only starters with a stated permissive licence. None of the starters has an Arabic or RTL setup, so RTL is rebuild work for every candidate. The GeekyAnts guide covers a runtime RTL switch with i18n-js or react-i18next (https://geekyants.com/en-us/blog/implementing-rtl-right-to-left-in-react-native-expo---a-step-by-step-guide).

## 2. Icons

| Rank | Asset | Source | Format | Licence | Attribution needed | Paid-app use | Dark-mode fit | Reason |
|---|---|---|---|---|---|---|---|---|
| 1 | Healthicons | https://healthicons.org ; LICENSE: https://raw.githubusercontent.com/resolvetosavelives/healthicons/master/LICENSE | SVG and PNG; outline and filled styles | CC0 1.0 Universal (project LICENSE, verified). Iconify and AllSVGIcons label it MIT; those labels conflict with the project file, which the notes treat as authoritative | No (a source note in the repo is good practice) | verified | Not checked. Monochrome SVG should recolour; test on navy | Base set for medical vocabulary (drugs, organs, lab, cells). Concept coverage for receptors and drug mechanisms was not checked against the catalogue. |
| 2 | Tabler Icons | https://github.com/tabler/tabler-icons ; LICENSE: https://raw.githubusercontent.com/tabler/tabler-icons/main/LICENSE | SVG, line (stroke) | MIT (verified; copyright Paweł Kuna 2020–2026) | Yes: keep the MIT notice in the app's licence screen | verified | Not checked | General UI and study-concept line icons for tabs, actions and states. Match stroke width to Healthicons outline. |

Not ranked (not verified in the notes): Phosphor, Lucide, Material Symbols, Font Awesome. Their licences were only recalled from memory, so they are not recommended until a LICENSE file is read.

## 3. Illustrations

| Rank | Asset | Source | Format | Licence | Attribution needed | Paid-app use | Dark-mode fit | Reason |
|---|---|---|---|---|---|---|---|---|
| 1 | Servier Medical Art | https://smart.servier.com/ ; terms: https://smart.servier.com/terms-of-use | Not stated in notes; check the download formats | CC BY 4.0 for the medical images (library terms, Section 3, verified) | Yes: "Images provided by Servier Medical Art (https://smart.servier.com/), licensed under CC BY 4.0." Also link the licence and say if changes were made | verified (library terms). Per-image licence unverified. Site content and Servier logos are not allowed | Not checked; flat or line style not checked visually | Only verified source with organ, cell and body-system art. Recolouring is permitted under CC BY 4.0, but the app must say changes were made. |

No other illustration source is verified for receptors, drug-receptor binding, molecules or cells. NIH BioArt is excluded (see Excluded). Wikimedia Commons and Openverse were not searched. Treat the receptor and mechanism artwork as a gap: draw it in the palette or commission it, and record the licence of any reference used.

## 4. Motion and UI effects

| Rank | Asset | Source | Format | Licence | Attribution needed | Paid-app use | Dark-mode fit | Reason |
|---|---|---|---|---|---|---|---|---|
| 1 | react-native-reanimated | https://github.com/software-mansion/react-native-reanimated ; LICENSE: https://raw.githubusercontent.com/software-mansion/react-native-reanimated/main/LICENSE | Code library | MIT, "Copyright (c) 2016 Software Mansion" (verified) | Yes: keep the copyright notice | verified | Not applicable (engine) | Press scale, staggered card reveals and page transitions in code. The notes' view that it covers press and completion feedback is an inference, not tested. |
| 2 | lottie-react-native | https://github.com/lottie-react-native/lottie-react-native ; LICENSE: https://raw.githubusercontent.com/lottie-react-native/lottie-react-native/master/LICENSE | Code library (plays Lottie JSON) | Apache-2.0 (verified) | Yes: keep the licence and any NOTICE file | verified | Not applicable | Plays loader and completion animations. |
| 3 | LottieFiles free animations (Lottie Simple License) | Licence: https://help.lottiefiles.com/animation-licensing-basics- ; loaders: https://lottiefiles.com/free-animations/loading | Lottie JSON | Lottie Simple License for free animations (help page verified). Per-file licence lines unverified | No (crediting encouraged) | verified for the licence type; per-file unverified | Not checked | Loader states. One loader of about 1.3 KB is reported in a search summary (unverified). No pulse, blood-flow, receptor-binding or concentration-curve animation was found. Premium files fall under separate terms. |
| 4 | react-native-confetti-cannon | https://www.npmjs.com/package/react-native-confetti-cannon | React Native library (about 495 stars, v1.5.2) | MIT on npm; LICENSE not fetched | If MIT: keep the notice | unverified | Not applicable | Likely completion burst. Confirm the LICENSE and maintenance before adoption. |
| 5 | Own Reanimated celebration (built in-house) | Not a source; recommended fallback | Code | Covered by Reanimated (MIT) | No | verified (via Reanimated) | Not applicable | No extra dependency. Recommended if the confetti libraries fail their licence or size checks. |

Not recommended or not researched: react-native-fast-confetti (needs Skia, reanimated and worklets; licence unverified), react-native-simple-confetti, react-native-confetti (v0.1.0, old), typegpu-confetti (GPU, unverified), canvas-confetti (ISC, but it is a web library), Rive community files (not researched), Motion and Moti (not researched).

Motion spec to carry over from the web app (CSS values, from the notes): duration `.24s`; easing `cubic-bezier(.22,.61,.36,1)`; press scale `.96`; tile-in 0.42 s from opacity 0, translateY 10 px and scale .97; topic-level rises 0.4–0.5 s. Use these as the starting tokens for native motion.

## 5. Arabic fonts

| Rank | Asset | Source | Format | Licence | Attribution needed | Paid-app use | Dark-mode fit | Reason |
|---|---|---|---|---|---|---|---|---|
| 1 | Readex Pro (already the site's default) | Files: https://iksir.zigzag.com.de/assets/fonts/fonts.css | woff2 subsets (arabic, latin-ext, latin), weights 400–700 | OFL. The live site ships an OFL licence file; text not read | Yes: ship the OFL text and copyright notice with the font files | unverified (OFL text not read) | Not applicable | Already the brand face for display and body. Arabic-first and in use on the live site. |
| 2 | Noto Naskh Arabic (the site's "book" reading option) | Same as above | woff2 subsets | OFL. The live site ships an OFL licence file; text not read | Yes: OFL notice | unverified | Not applicable | Reading mode for long lecture notes. Keeps the site's option. |
| 3 | IBM Plex Sans Arabic | https://fonts.google.com/specimen/IBM%2BPlex%2BSans%2BArabic/about | Google Fonts family | OFL in Google Fonts metadata (seen in search); another aggregator says SIL OFL 1.1 | Yes: OFL notice | unverified | Not applicable | Candidate body face if Readex Pro is replaced. Readable at small sizes according to the notes' inference only. |
| 4 | Tajawal | https://fontsource.org/fonts/tajawal/about | Fontsource package | OFL-1.1 per Fontsource only; Google Fonts metadata not confirmed | Yes: OFL notice | unverified | Not applicable | Alternative body face. Confirm the licence at source. |
| 5 | Noto Kufi Arabic | https://fontsource.org/fonts/noto-kufi-arabic/about | Google Fonts family | OFL per Google Fonts metadata (seen in search) | Yes: OFL notice | unverified | Not applicable | Geometric; suited to headings only, per the notes' inference. |

## Brand consistency

**Logo mismatch in the web app.** The header mark uses the gradient `#00C2A8 → #1F63F0` with a navy `#071A33` inner drop. The app icon (`icon.svg`, 512 px, rounded 112 px rectangle on `#071A33`) uses `#00E5BE → #2B7BFF` with a white inner drop. The two are close but not the same. Use the `icon.svg` pair on mobile, because it matches the brand hex `#00E5BE`. Retire the header variant on mobile.

**Palette to use.** Dark navy is the default, matching the brief and the site's `:root` tokens:
- paper `#071A33`; surface `#0E2544`; foil `#15304F`; line `#21406A`
- ink `#EAF6FF`; muted `#9DB3CE`
- accent `#00E5BE`; accent-ink `#031512`
- accent-2 `#2B7BFF` (gradient only, as on the site)
- amber `#FFC46B`; amber-soft `#3A2D12`

Light mode: the site's emerald light tokens use a different accent (`#0A6B52`), not `#00E5BE`. Choose this deliberately. The blue (`#2B5FA8`) and sand themes are not recommended for mobile.

**Contrast (calculated here with the WCAG formula; not from the notes).** The notes say contrast was not checked. These are the ratios for the main pairs:

| Pair | Ratio |
|---|---|
| ink `#EAF6FF` on paper `#071A33` | 15.88 |
| ink `#EAF6FF` on surface `#0E2544` | 13.99 |
| accent `#00E5BE` on paper `#071A33` | 10.75 |
| accent-ink `#031512` on accent `#00E5BE` | 11.56 |
| amber `#FFC46B` on paper `#071A33` | 11.09 |
| muted `#9DB3CE` on paper `#071A33` | 8.11 |
| muted `#9DB3CE` on surface `#0E2544` | 7.15 |
| header teal `#00C2A8` on paper `#071A33` | 7.71 |
| light accent `#0A6B52` on light paper `#ECF1ED` | 5.67 |
| light ink `#10231E` on light paper `#ECF1ED` | 14.34 |

All dark pairs listed clear 4.5:1 for normal text. These are for the listed pairs only; the notes say the site's `tools/check_contrast.py` is not public.

## What the mobile build must add

Based on the gaps in `app_review.md`:

1. **Onboarding.** The web app has none beyond an install hint. Add a first-run flow: language choice (Arabic default), the study-tool disclaimer, and what is free and what is Plus.
2. **Accounts or sync decision.** Progress is device-local only: bookmarks, completed marks, last-read, the study log and the theme all live in `localStorage` under `pharmlib.v1`. Decide between local-only at launch or accounts with sync later. Inference: web device storage will not carry over to a native app automatically, so tell users that.
3. **Push and study reminders.** The web app has no `Notification` or push code. Use local notifications for reminders. Use push only if accounts exist.
4. **Share.** The web app has no `navigator.share` code. Add native share for topics and lectures. Shared text must keep the study-tool disclaimer and the source citation.
5. **Haptics.** None on the web. Add light haptics on press and completion, tied to a setting.
6. **Purchase flow for the Plus tier.** The deployed build sets `PLUS_MODE = "open"`, and the code has a `plus` access tag, but there is no payment code. The mobile build needs a store-billing decision and a paywall. The notes do not cover app-store billing rules, so that check is open.
7. **RTL rebuild.** The web app is RTL by default and uses logical CSS properties (51 logical, 4 physical declarations). Native needs `I18nManager` RTL, mirrored layouts, mirrored chevrons, icons and progress bars, and an Arabic type check. No starter provides this.
8. **Reduced motion.** The web app uses a global `prefers-reduced-motion` kill switch in CSS. That does not carry over. The native build must read the OS reduce-motion setting and turn off or shorten the motion in section 4.
9. **Quiz scoring and spaced review.** Quiz blocks only reveal an answer. The spaced-review hook is marked "phase 2" in the code. Mobile needs a scheduler, scoring and history.
10. **Content updates and offline.** The web app precaches the notes with a service worker. Native needs a bundle-or-download plan with versioning, and it must keep the per-topic source list.
11. **Disclaimer and source markers.** Keep the footer wording ("إكسير أداة للمذاكرة، مش تشخيص ولا وصف علاج") and the `[s1]`-style source markers. Design assets must carry no medical claims.
12. **Arabic numerals.** Arabic-Indic and Western numerals were not checked on the rendered site. Check them on device.

## Excluded

| Candidate | Reason |
|---|---|
| NIH BioArt | Terms not read. The About page's "made available for use in figures, presentations, websites, and print materials" is an intended-use statement, not a licence. `/terms` was not fetched. Per-contributor licences are likely. Read the terms before any use. |
| Servier site content, Servier logos | Not allowed. Site layout, navigation and text are excluded from CC BY 4.0, and logos and trademarks cannot be modified without consent. |
| Servier FAQ (search summaries) | Not fetched. Not used as a licence basis. |
| rifandani/expo-app | Archived by its owner on 1 Sep 2026 (read-only). |
| Memo Free UI Kit, PharmaEase, NovaRN | Licence unclear. Held until a licence is read. |
| Medix, EduVerse, ArCode, Jolingo, Wordino, Learning Language App, Grip Quiz, Qwezy, eStudro, Medlink, osler, Doctor Appointment kits, Dark Medical Dashboard | Leads from search or store pages. Licence and price not verified. |
| Flatlogic React Native starter | Not fetched. Onboarding and dashboard content unverified. |
| toyamarodrigo/expo-router-template, ritmillio/expo-starter-kit | Licence, date and screens unverified. |
| Open Mushaf Native | A full Quran reader app, not a template. MIT per README, but the LICENSE text was not seen. Reference only; do not copy code or content. |
| expo-rtl | Licence and maintenance unverified (guessed GitHub URL returned 404). |
| canvas-confetti | ISC licence, but a web library with no React Native fit. |
| react-native-fast-confetti | Needs Skia, reanimated and worklets (heavy). Licence unverified. |
| react-native-confetti (cdvntr, v0.1.0) and typegpu-confetti | Old or GPU-based; licence unverified. |
| Iconify and AllSVGIcons as licence sources for Healthicons | Their MIT labels conflict with the project's CC0 LICENSE. Use the project file. |
| Phosphor, Lucide, Material Symbols, Font Awesome | Not verified in the notes. Not ranked. |
| Rive community files; Motion and Moti | Not researched. |
| Wikimedia Commons, Openverse | Not searched. |
| Figma Community pages | Not reachable in the notes' research. Re-check each file on its own page. |
| Dribbble, Creative Market, TemplateMonster, Gumroad leads | Unverified; not fetched. |
| Free LottieFiles loaders with "inspired by" another licence | Check each file's licence line before use. |

## Open items to verify before shipping

- [ ] Read the Envato Elements licence terms for Educa: paid-app distribution, the template-resale rule, and the subscription terms. Preview the file for dark mode and RTL. Decide to buy or design in-house.
- [ ] Read the LICENSE file (not only the README) for Obytes, the Expo examples and Rootstrap. Keep the MIT notice in the app.
- [ ] Check the commit dates for every starter against the two-year rule. The notes could not see them.
- [ ] Re-read the Servier SMART terms for each image used. Record the source of each file, add the credit line in the app, and record any recolouring.
- [ ] Decide the source for receptor, drug-mechanism, cell and molecule art: draw it in the palette or commission it. If NIH BioArt is considered, read `/terms` first.
- [ ] Browse the Healthicons catalogue for receptor, drug, cell and lab coverage. Confirm the CC0 statement in the project LICENSE for the exact package used.
- [ ] Normalise stroke width across Healthicons and Tabler.
- [ ] For each LottieFiles animation: the licence line on its page, size under 50 KB, no "inspired by" licence, no DRM, and no bundled packs.
- [ ] Fetch the LICENSE, bundle size and maintenance status for the chosen confetti library, or use the in-house Reanimated celebration.
- [ ] Fetch the OFL text for Readex Pro, Noto Naskh Arabic, IBM Plex Sans Arabic, Tajawal and Noto Kufi Arabic. Confirm Tajawal's Google Fonts metadata. Ship the OFL notices.
- [ ] Render Arabic on device: numerals, Readex Pro against Noto Naskh in long text, and Latin drug names inside RTL lines (the site wraps them in `bdi`).
- [ ] Run the contrast checks for every text and background pair the app uses. The table above covers only the main pairs.
- [ ] Decide the logo variant (use the `icon.svg` pair) and export the mobile icon.
- [ ] Decide whether light mode ships, and if it does, check its contrast on the light tokens.
- [ ] Decide the accounts or sync model and the purchase model, and check the app-store billing rules (not covered by the notes).
- [ ] If lectures will embed video, confirm the meaning of the 11-character lecture IDs (the notes did not confirm they are YouTube IDs).
- [ ] Test reduced-motion behaviour on device, with the OS setting on and off.

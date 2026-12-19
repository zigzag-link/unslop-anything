# Iksir Mobile App: Icons, Scientific Illustrations, Motion and UI Effects

Research scope: asset sources for Iksir, an Arabic RTL pharmacology study app (brand: navy #071A33, teal #00E5BE). Dated as of 2026-12-19. Sources were fetched or searched this session. Items marked **[UNVERIFIED]** were not confirmed against a primary licence text.

## Which medical icon sets are consistent, broad, SVG and permissively licensed?

### Takeaway
Healthicons is the strongest verified option for medical icons: its icon files are under CC0 1.0, so no attribution is needed and commercial use is allowed. Tabler Icons (MIT, verified) is a good general-purpose line set for UI and study-concept icons. Other icon sets named in the brief (Phosphor, Lucide, Material Symbols, Font Awesome) were not verified this session.

### Cited Findings
- Healthicons icons are dedicated to the public domain under CC0 1.0 Universal, per the project's LICENSE file: "are in the public domain under CC0 1.0 Universal." The MIT licence applies only to the healthicons.org website code. The SVG and PNG files in `public/icons` and the npm packages fall under CC0. — [Healthicons LICENSE](https://raw.githubusercontent.com/resolvetosavelives/healthicons/master/LICENSE); project statement at [healthicons.org/history](https://healthicons.org/history)
- Healthicons ships outline and filled styles in SVG and PNG. — [Project Awesome listing](https://project-awesome.org/r/resolvetosavelives-healthicons)
- Third-party aggregators label Healthicons as MIT (Iconify and AllSVGIcons), which conflicts with the CC0 statement in the project's own LICENSE file. The project file is the authoritative source; the aggregator labels are wrong or refer to the code. — [Iconify healthicons](https://icon-sets.iconify.design/healthicons/z); [AllSVGIcons](https://allsvgicons.com/pack/healthicons/)
- Tabler Icons is MIT, copyright 2020–2026 Paweł Kuna, per the LICENSE file. — [tabler-icons LICENSE](https://raw.githubusercontent.com/tabler/tabler-icons/main/LICENSE)
- Phosphor, Lucide, Material Symbols and Font Awesome: **not verified this session.** Prior knowledge suggests Phosphor and Lucide are MIT or ISC, Material Symbols is Apache-2.0, and Font Awesome Free icons are CC BY 4.0, but none of this was checked against a live LICENSE file. **[UNVERIFIED]**

### Inferences
- Healthicons covers the medical vocabulary (drugs, organs, lab, cells) better than a general-purpose set, so it should be the base medical set. Coverage of specific pharmacology concepts (receptors, drug mechanisms) was not checked; confirm against the icon catalogue before committing.
- Mixing Healthicons (filled and outline) with Tabler (line) may produce a stroke-weight mismatch. Pick one style for the app and normalise stroke width.
- Because Healthicons is CC0, a license notice in the app is optional, but keeping the source in the repo is good practice.

### Gaps
- Did not browse the Healthicons icon catalogue to confirm concept coverage (drugs, receptors, cells, lab).
- Phosphor, Lucide, Material Symbols and Font Awesome licences need a primary-source check before use.
- Iconify and AllSVGIcons pages were search-result snippets only; they were not fetched.

## Which scientific illustration sources cover receptors, drug-receptor binding, cells, and body systems, and what are their exact licence terms?

### Takeaway
Servier Medical Art is the best verified candidate: its medical images are CC BY 4.0, which permits commercial use and modification and requires attribution (credit line, licence link, note of changes). NIH BioArt could not be verified; its About page gives no licence text, and its Terms page was not fetched. Treat BioArt as unusable until its terms are read.

### Cited Findings
- Servier Medical Art images are licensed under CC BY 4.0. The terms allow copying and redistribution "including for commercial purposes" and remixing "including commercial use." — [Servier SMART terms, Section 3](https://smart.servier.com/terms-of-use)
- Attribution: "You must give appropriate credit to Servier Medical Art, provide a link to the license, and indicate if changes were made." Attribution must not suggest Servier endorses the user. The sample credit line is "Images provided by Servier Medical Art (https://smart.servier.com/), licensed under CC BY 4.0." — [Servier SMART terms](https://smart.servier.com/terms-of-use)
- Carve-out: the Site Content (page layout, navigation, text) is excluded from CC BY 4.0 and cannot be reproduced or modified without prior written authorisation. Servier logos and trademarks cannot be modified without consent. — [Servier SMART terms](https://smart.servier.com/terms-of-use)
- Servier's "Section 6" says site content cannot be used for the benefit of a company or for commercial purposes unless the CC licence says otherwise. For the medical images, CC BY 4.0 takes precedence. — [Servier SMART terms](https://smart.servier.com/terms-of-use)
- Search-result summaries of Servier's FAQ say no written permission is needed, that paid courses and subscription platforms are fine with attribution, and that the images should not be used as a logo. These FAQ pages were not fetched directly. **[UNVERIFIED on the FAQ pages]** — [Servier SMART FAQ, via search](https://smart.servier.com/using-smart-images-what-you-can-do)
- NIH BioArt: the About page says the icons are "made available for use in figures, presentations, websites, and print materials." This is an intended-use statement, not a licence. The Terms & Conditions page (/terms) was linked but not fetched. — [NIH BioArt About](https://bioart.niaid.nih.gov/about)

### Inferences
- Servier is usable in a paid app provided attribution is shown in the app (e.g., an About or Credits screen with the Servier credit line and the CC BY 4.0 link). Because CC BY 4.0 permits modification, Servier art can be recoloured to the Iksir palette, but the app must then say changes were made.
- Servier's clinical-trial and corporate sites have stricter terms. Only images from the SMART library should be used, and each file's source should be noted.
- Per-image conditions: the SMART terms apply CC BY 4.0 to the library's medical images. Whether any individual image carries a different licence was not checked. **[UNVERIFIED per image]**
- BioArt likely has per-contributor terms, which makes it harder to use in a paid app without checking each image.

### Gaps
- BioArt licence terms: /terms was not fetched. Per-contributor conditions are unknown.
- Servier FAQ wording (permission, course use, logo prohibition) was read from search summaries, not the page.
- No verified sources were found for cell biology, receptor, or molecule illustrations beyond Servier and BioArt. Other sources (e.g., Wikimedia Commons, Openverse) were not searched and should be checked per image.
- Flat or line style of the Servier art was not checked visually.

## Which free Lottie or Rive animations are small (under 50 KB) and have clear licences?

### Takeaway
Free LottieFiles animations are covered by the Lottie Simple License, which permits commercial use in apps and does not require attribution (attribution is encouraged). This is verified from LottieFiles' help page. Individual loader files were not fetched, so their sizes are unconfirmed. Rive was not researched.

### Cited Findings
- Lottie Simple License, free animations: commercial use "in business projects, websites, apps, and products"; attribution is skipped, though crediting is "strongly encouraged"; modification and redistribution are allowed. Shared or modified versions stay under the same licence; you may not add your own terms or DRM, and you may not compile LottieFiles animations to build a competing service. — [LottieFiles animation licensing basics](https://help.lottiefiles.com/animation-licensing-basics-)
- Premium animations are sold on paid plans under the Terms of Sale, which include a commercial licence. They are governed by different terms. — [LottieFiles animation licensing basics](https://help.lottiefiles.com/animation-licensing-basics-)
- Search summaries show individual free loader pages stating "Lottie Simple License" and one loader of about 1.3 KB, with another loader described as inspired by an MIT-licensed CSS loader. These pages were not fetched. **[UNVERIFIED sizes and per-page licence lines]** — [LottieFiles loader search](https://lottiefiles.com/free-animations/loading)
- LottieFiles' free-animations licence page fetch returned no licence text. **[NOTED]** — [LottieFiles licence page](https://lottiefiles.com/free-animations/licenses)

### Inferences
- Free LottieFiles loaders are usable in a paid app with no attribution required. Check each file's licence line on its own page before shipping, because a page may say "inspired by" another licence.
- The Lottie Simple License forbids collecting animations for a competing service, which Iksir would not do, but it means a whole pack should not be bundled as a product.
- Size under 50 KB must be checked per file; loaders are typically small, but no size was verified.

### Gaps
- No individual Lottie file was fetched, so sizes and exact licence lines are unverified.
- Rive community files were not researched. Their licence labels are unknown; treat as a gap.
- No pulse, blood-flow, drug-receptor binding or concentration-curve animations were found or checked.

## Which open-source React Native libraries cover press scale, staggered reveals, progress, and confetti or celebration, and what are their licences?

### Takeaway
Verified licences: react-native-reanimated is MIT, lottie-react-native is Apache-2.0, and canvas-confetti (web) is ISC. Several React Native confetti libraries are listed MIT on npm or ecosystem pages, but their LICENSE files were not fetched. Motion, Moti and press/stagger libraries were not verified.

### Cited Findings
- react-native-reanimated is MIT, "Copyright (c) 2016 Software Mansion." — [Reanimated LICENSE](https://raw.githubusercontent.com/software-mansion/react-native-reanimated/main/LICENSE)
- lottie-react-native is Apache License 2.0. — [lottie-react-native LICENSE](https://raw.githubusercontent.com/lottie-react-native/lottie-react-native/master/LICENSE)
- canvas-confetti is ISC. It is a web library; it does not run in React Native without a wrapper or WebView. — [canvas-confetti LICENSE](https://raw.githubusercontent.com/catdad/canvas-confetti/master/LICENSE)
- Confetti libraries listed MIT on npm or ecosystem pages (LICENSE files not fetched): react-native-confetti-cannon (VincentCATILLON, about 495 stars, v1.5.2); react-native-fast-confetti (AlirezaHadjar, Skia-based, needs reanimated, react-native-skia and react-native-worklets); react-native-simple-confetti (needs reanimated and react-native-svg); react-native-confetti (cdvntr, older, v0.1.0); typegpu-confetti (GPU, via react-native-wgpu). **[UNVERIFIED LICENSE files]** — [react-native-confetti-cannon on npm](https://www.npmjs.com/package/react-native-confetti-cannon); [react-native-fast-confetti](https://docsearch.algolia.com/mcp/docs/repo/alirezahadjar/react-native-fast-confetti); [react-native-simple-confetti](https://www.npmjs.com/package/react-native-simple-confetti)
- Motion (framer-motion), Moti, and press-scale or staggered-reveal examples were not searched or fetched. **[NOT RESEARCHED]**

### Inferences
- Reanimated (MIT) plus lottie-react-native (Apache-2.0) covers loaders, completion animations and press feedback without a paid dependency. Both licences permit commercial use with notice retained.
- For confetti, react-native-confetti-cannon or react-native-fast-confetti are the likely picks, but confirm each LICENSE file before adoption. fast-confetti adds Skia as a heavy dependency.
- canvas-confetti is not a direct fit for React Native.

### Gaps
- Motion, Moti, press-scale (Pressable wrappers) and staggered-list libraries were not checked.
- LICENSE files for the confetti packages were not fetched.
- Bundle size and maintenance status were not checked.

## Which Arabic-compatible free fonts pair well, and are they OFL?

### Takeaway
Noto Kufi Arabic and IBM Plex Sans Arabic are listed as OFL in Google Fonts metadata (seen in search results). Tajawal is OFL-1.1 per Fontsource, but its Google Fonts metadata was not confirmed. All three are open-source fonts suitable for commercial apps. Full OFL text was not fetched for any of them.

### Cited Findings
- Noto Kufi Arabic: Google Fonts metadata (`ofl/notokufiarabic/METADATA.pb`) lists its licence as OFL. — [Google Fonts metadata, via search](https://raw.githubusercontent.com/google/fonts/2796410152d4f9524b68ed46e69c1b60f8e0f7c3/ofl/notokufiarabic/METADATA.pb); [Fontsource Noto Kufi Arabic](https://fontsource.org/fonts/noto-kufi-arabic/about)
- IBM Plex Sans Arabic: Google Fonts metadata (`ofl/ibmplexsansarabic/METADATA.pb`) lists OFL; another aggregator gives SIL OFL 1.1. — [Google Fonts metadata, via search](https://raw.githubusercontent.com/google/fonts/2796410152d4f9524b68ed46e69c1b60f8e0f7c3/ofl/ibmplexsansarabic/METADATA.pb); [Google Fonts specimen](https://fonts.google.com/specimen/IBM%2BPlex%2BSans%2BArabic/about)
- Tajawal: Fontsource lists OFL-1.1. No Google Fonts metadata entry was found in the results. — [Fontsource Tajawal](https://fontsource.org/fonts/tajawal/about)
- Under the OFL, distributed modified versions must keep the OFL licence. Bundling the unmodified font files in an app is permitted. — [OFL summary via search](https://fontsource.org/fonts/tajawal/about) **[secondary source; OFL text not fetched]**

### Inferences
- All three are free for commercial app use. Bundle the unmodified font files, and include the OFL text in the app's third-party licence notices.
- For Arabic UI body text, IBM Plex Sans Arabic and Tajawal are likely the readable choices; Noto Kufi Arabic is geometric and suits headings. Visual pairing was not checked.

### Gaps
- OFL text was not fetched from the official repositories.
- Tajawal's Google Fonts entry was not confirmed.
- Pairing and rendering quality were not reviewed.

## Summary of blockers
- No asset verified so far forbids shipping in a paid app.
- Conditional: Servier Medical Art (requires attribution in-app; CC BY 4.0); Servier site content is excluded and must not be reused.
- Unverified: NIH BioArt (terms not read; per-contributor licences likely), Rive community files, and most confetti/motion libraries.
- Not researched: Phosphor, Lucide, Material Symbols, Font Awesome (only prior knowledge), Motion/Moti, Rive.

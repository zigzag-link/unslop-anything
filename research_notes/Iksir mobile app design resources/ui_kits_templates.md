# Mobile UI Kits and App Templates for Iksir (Arabic RTL pharmacology study app)

Research date: 2026-12-19. Brand reference: deep navy #071A33, teal accent #00E5BE.

Verification status: Figma Community pages could not be fetched directly, and most repo pages did not show commit dates. Items marked **UNVERIFIED** had no readable licence. Items marked **LICENCE UNCLEAR** had a licence claim without a licence file or usable terms. Nothing below is cleared for a paid app unless the Takeaway says so.

## Key Question 1: Which free or affordable kits include study, learning, flashcard, quiz, or course screens, and which include healthcare screens?

### Takeaway
No free Figma kit with both flashcard/quiz screens and a clear commercial licence was confirmed. The closest free study-style candidate is Memo (card-based study UI), but its licence does not address paid apps. The strongest paid study-style candidate with a stated commercial licence is Educa on Envato Elements (45 screens, subscription), though its dark mode and RTL support are not stated. For healthcare, PharmaEase is the closest match (dark/light mode, medicine screens), but it is an e-commerce pharmacy app, not a study app, and it has no stated licence.

### Ranked shortlist (study and healthcare design kits)

1. **Educa – Education Mobile App UI Kit (Figma), Pathfinderstd, Envato Elements**: 45 mobile screens, FIG format, "Lifetime commercial license" bullet on the page; subscription from $16.50/month to download. Strongest study-app fit with a stated commercial licence. Dark mode and RTL not mentioned. Licence terms page did not load, so confirm the full terms before shipping. — [Source](https://elements.envato.com/educa-education-mobile-app-ui-kit-figma-Z996ZW9)
2. **PharmaEase – Medicine Mobile App UI Kit, Seju UI/UX (Topmate)**: $4, Figma source files, 200+ screens, supports dark and light modes, medicine search, prescription upload. Strong healthcare visual fit, but the flows are pharmacy e-commerce, not study. No licence or commercial-use statement on the page, so **LICENCE UNCLEAR**. Page also notes images are from Pexels and Unsplash, which need their own licence check. — [Source](https://topmate.io/seju_ui_ux/1575714)
3. **Memo Free UI Kit on Figma (Olympus, launched 2021)**: free; card-based study concept (spaced repetition for programming study), so it is the closest free fit to flashcard screens. Two Figma files named: "Memo UI Kit (Community)" and "Memo Mobile (Community)". The creator states "You may also use these files in your own projects", but no licence is named and paid apps are not addressed. **LICENCE UNCLEAR for a paid app.** The linked repo (github.com/olmps/memo) was not checked for a licence. — [Source](https://www.producthunt.com/products/memo-free-ui-kit-on-figma)
4. **EduVerse – Elearning App UI (free download), Dribbble**: listed as a free education app UI kit for Figma. The page fetch returned empty, so the licence and file details are **UNVERIFIED**. — [Source](https://dribbble.com/shots/22264605-EduVerse-Elearning-App-UI-FREE-DOWNLOAD)
5. **ArCode quiz and course app (CodeCanyon)**: listing says 82 premium screens; Figma part is described as free, Flutter code is paid. Not fetched. Licence **UNVERIFIED**. Flutter code, not Figma, is the paid part. — [Source](https://codecanyon.net/item/arcode-android-ios-figma-ui-kit-flutter-programing-language-course-quiz-app/50879782)
6. **Medix – Healthcare and Medical Mobile App UI Kit (Gumroad, jbnui)**: title only was readable. Price, screens, dark mode and licence not confirmed. **UNVERIFIED.** — [Source](https://jbnui.gumroad.com/l/medix-app-ui-kit)

Leads only (from search snippets, not fetched, no licence read): Jolingo language-learning kit (Dribbble), Wordino and Learning Language App UI Kit (Creative Market), Grip Quiz (TemplateMonster), Qwezy quiz UI kit (TemplateMonster), eStudro online learning app (Creative Market), Doctor Appointment kits (Dribbble, Gumroad, light and dark variants, prices not shown), osler telehealth dark-mode kit (Dribbble, external store), Medlink (Gumroad, 60 light + 60 dark screens, price not shown), Dark Medical Dashboard UI Kit for Figma (Design Shack). All **UNVERIFIED**.

### Cited Findings
- Educa: 45 mobile screens, FIG file, Figma app, "Lifetime commercial license" bullet, subscription from $16.50/month — [Envato Elements](https://elements.envato.com/educa-education-mobile-app-ui-kit-figma-Z996ZW9)
- PharmaEase: $4, 200+ screens, dark and light modes, medicine search and ordering, prescription upload, no stated licence — [Topmate](https://topmate.io/seju_ui_ux/1575714)
- Memo: "You may also use these files in your own projects"; "built this Mobile UI Kit totally free"; launched 2021; no licence named — [Product Hunt](https://www.producthunt.com/products/memo-free-ui-kit-on-figma)
- Search results surfaced no Figma Community file with an explicit commercial-use licence for a study app — [WebSearch: Figma community education kits](https://www.figma.com/community) (search index, no page fetched)

### Inferences
- Study-specific free kits are scarce. Most free study kits are marketing-style or lack a licence statement. Budget a paid kit or a custom design pass.
- Healthcare visual language (PharmaEase) can be borrowed, but the e-commerce screens do not match a study app.

### Gaps
- Figma Community pages were not reachable, so no Figma Community licence could be read directly. Any Figma Community file must be re-checked on its own page before use.
- No kit was confirmed to have dark mode and study screens together, except PharmaEase (healthcare, not study).
- No kit was checked against the navy/teal palette, since colours were not visible in fetched content.

## Key Question 2: Which React Native or Expo starters have production-quality onboarding, tab navigation, and dashboard screens, with a permissive licence?

### Takeaway
No candidate was confirmed to have onboarding, tabs and a dashboard together. The best permissive base is Obytes React Native Template (MIT, 4.4k stars, Expo Router, NativeWind, i18next), which is architecture-strong but does not list onboarding, tabs or dashboard screens. Use the official Expo default template with native tabs (SDK 58+) as the screen baseline, and build onboarding and dashboard on top.

### Ranked shortlist (code starters)

1. **Obytes react-native-template-obytes** — MIT ("This project is MIT licensed"), ~4.4k stars, 711 commits, latest Expo SDK with Expo Router, NativeWind (Tailwind), Zustand, react-native-mmkv, i18next + ESLint. Auth flow included. Onboarding, tabs, dashboard and profile not mentioned. Dark mode not explicitly described. RTL not mentioned. Last commit date not visible. Best permissive base for architecture. — [Source](https://github.com/obytes/react-native-template-obytes)
2. **Official Expo default template / expo/examples** — expo/examples repo states MIT licence (full text not on page), ~991 commits. No tabs, onboarding, dashboard or RTL example folder was visible on the fetched page. Use `npx create-expo-app@latest` default template as the safe baseline; native tabs are in `expo-router/native-tabs` for SDK 58+ (SDK 54–57 use `expo-router/unstable-native-tabs`). — [Source](https://github.com/expo/examples); [Expo tabs docs](https://docs.expo.dev/router/advanced/tabs.md); [Expo native tabs docs](https://docs.expo.dev/router/advanced/native-tabs.md)
3. **Rootstrap react-native-template** — MIT ("This project is MIT licensed"), 27 stars, 1,223 commits, Expo Router, i18next, Tailwind, react-query, react-hook-form, EAS, GitHub Actions. Onboarding, tabs, dashboard, dark mode, RTL not mentioned. Last update not visible. Good engineering setup; screens absent. — [Source](https://github.com/rootstrap/react-native-template)
4. **toyamarodrigo/expo-router-template** — Expo 54, Expo Router 6, NativeWind 4, Bun, ~37 stars (from search snippet). Licence, maintenance date and screens **UNVERIFIED** (not fetched). — [Source](https://github.com/toyamarodrigo/expo-router-template)
5. **ritmillio/expo-starter-kit** — described as a streamlined Expo Router template. Licence, date and screens **UNVERIFIED**. — [Source](https://github.com/ritmillio/expo-starter-kit)
6. **Om7035/novarn (NovaRN)** — README says "MIT © NovaRN", but no LICENSE file is visible in the repo tree, so **LICENCE UNCLEAR**. Has login, home tab, tasks tab, and light/dark/system theme with NativeWind `dark:` classes. 2 stars, 27 commits, no dates. No onboarding, dashboard, profile, settings, or RTL. — [Source](https://github.com/Om7035/novarn)
7. **Open Mushaf Native (adelpro)** — MIT per README (LICENSE link points to `main` while repo default is `develop`; full text not seen). Expo SDK 58+ required. Full Quran reader app, not a starter. Strongest Arabic-content reference (Arabic privacy policy, RTL mention for Live Activity/notifications). Not a template, so only useful as reference. — [Source](https://github.com/adelpro/open-mushaf-native)

Excluded:
- **rifandani/expo-app** — MIT with LICENSE file, but the repo was archived by its owner on 1 Sep 2026 (read-only). Excluded for production use. Tamagui config present; screens and dark mode not confirmed. — [Source](https://github.com/rifandani/expo-app)

### Cited Findings
- Obytes: "This project is MIT licensed"; latest Expo SDK with Expo Router; Zustand, react-native-mmkv, i18next — [GitHub](https://github.com/obytes/react-native-template-obytes)
- Rootstrap: "This project is MIT licensed"; Expo Router pre-installed with examples; i18next — [GitHub](https://github.com/rootstrap/react-native-template)
- NovaRN: "MIT © NovaRN" in README; no LICENSE file in tree; light/dark/system theme with NativeWind — [GitHub](https://github.com/Om7035/novarn)
- rifandani/expo-app: "This repository was archived by the owner on Sep 1, 2026" — [GitHub](https://github.com/rifandani/expo-app)
- Expo docs: native tabs in `expo-router/native-tabs` for SDK 58+ — [Expo docs](https://docs.expo.dev/versions/v58.0.0/sdk/router/native-tabs.md)

### Inferences
- The Obytes and Rootstrap starters are the most mature permissive bases, but neither confirms onboarding, tabs or dashboard. Expect to build these screens.
- NovaRN is the only candidate with a visible dark-mode implementation. Its licence gap must be closed before use.

### Gaps
- No repo's last-commit date was visible. The "updated within 2 years" test cannot be confirmed for Obytes, Rootstrap, expo/examples, or NovaRN. The repos show commit counts but not dates.
- No RN or Expo starter was confirmed with onboarding plus dashboard screens. The Flatlogic React Native starter (described in search snippets as free and MIT, with many components) was not fetched; its onboarding and dashboard content is **UNVERIFIED**.

## Key Question 3: Which kits support RTL or Arabic already, and how much work would rebuilding them need?

### Takeaway
No kit or starter reviewed was confirmed to ship with Arabic RTL support. Rebuilding RTL is required for every candidate. The practical path is React Native's I18nManager with a forced-RTL flag, plus a runtime direction switch (no app restart) using the approach described in the GeekyAnts guide. Expect moderate work: layouts, icon direction, and per-screen mirroring.

### Cited Findings
- Open Mushaf Native has RTL layouts and Arabic content, but only for notifications and Live Activity in the README; full UI localisation is not described — [GitHub](https://github.com/adelpro/open-mushaf-native)
- Obytes and Rootstrap use i18next; RTL not mentioned on either page — [Obytes](https://github.com/obytes/react-native-template-obytes), [Rootstrap](https://github.com/rootstrap/react-native-template)
- GeekyAnts guide covers RTL in Expo, including switching direction at runtime without restart with i18n-js and react-i18next — [GeekyAnts](https://geekyants.com/en-us/blog/implementing-rtl-right-to-left-in-react-native-expo---a-step-by-step-guide); [GeekyAnts runtime switch](https://geekyants.com/blog/implementing-right-to-left-rtl-support-in-expo-without-restarting-the-app)
- expo-rtl is described in a search snippet as a community library that propagates direction via React context and flips styles in JavaScript for Arabic, Hebrew, Persian and Urdu — [WebSearch snippet](https://dev.to/geekyants-inc/implementing-rtl-right-to-left-in-react-native-expo-a-step-by-step-guide-m01). Licence and package details **UNVERIFIED** (a guessed GitHub URL returned 404).
- Design-kit side: none of the Figma kits above mention RTL or Arabic — [Educa](https://elements.envato.com/educa-education-mobile-app-ui-kit-figma-Z996ZW9), [PharmaEase](https://topmate.io/seju_ui_ux/1575714)

### Inferences
- Rebuilding RTL on Obytes or Rootstrap means: enable I18nManager RTL, mirror flex and icon directions, mirror chevrons and progress bars, and check Arabic typography (font and line-height). This is more work than picking a kit that already has RTL, but there is no such kit in the sources.
- Figma kits need their own RTL pass: text alignment, icon mirroring, and Arabic font swap. Arabic numerals and tab order also need checking.

### Gaps
- No Arabic-first study template was found on GitHub or in search results.
- Effort estimate is an inference, not measured. No RTL build was tested.

## Key Question 4: Are there paid kits worth recommending if the free options are weak? Include price and licence summary.

### Takeaway
Yes. Educa (Envato Elements, subscription from $16.50/month, 45 screens, "Lifetime commercial license" bullet) is the best-documented paid option for a study app. PharmaEase ($4, 200+ screens, dark mode) is the cheapest, but it is e-commerce and has no stated licence. Neither has RTL. Confirm licence terms before purchase; Envato's license-terms page did not load.

### Cited Findings
- Educa: subscription from $16.50/month; 45 screens; FIG file; "Lifetime commercial license" — [Envato Elements](https://elements.envato.com/educa-education-mobile-app-ui-kit-figma-Z996ZW9)
- PharmaEase: $4; Figma source; 200+ screens; dark/light; no licence stated — [Topmate](https://topmate.io/seju_ui_ux/1575714)
- Medix: title readable, price and licence not — [Gumroad](https://jbnui.gumroad.com/l/medix-app-ui-kit)
- Envato licence summary page did not load (404 on the tested URL), so its commercial-app terms are **UNVERIFIED** beyond the Educa bullet.

### Inferences
- A paid kit is worth it for a visual base if the licence covers paid-app distribution. Educa is the candidate to verify first.
- Subscription licences from marketplaces often allow use in apps but restrict resale of the source template. Verify before buying.

### Gaps
- Price and licence for Medix, EduVerse (paid tiers), ArCode, Jolingo, Wordino, Grip Quiz and Qwezy were not verified.
- No healthcare kit was found with both study screens and a stated commercial licence.

## Key Question 5: Which candidates are outdated or unsuitable and should be excluded?

### Takeaway
Exclude rifandani/expo-app (archived 1 Sep 2026). Exclude or hold back any candidate with no readable licence (Memo, NovaRN, PharmaEase, Medix, EduVerse) until the licence is confirmed. Sketch-only and XD-only files were not checked in this pass.

### Cited Findings
- rifandani/expo-app: archived by owner on 1 Sep 2026 — [GitHub](https://github.com/rifandani/expo-app)
- Memo: launched 2021, no licence named — [Product Hunt](https://www.producthunt.com/products/memo-free-ui-kit-on-figma)
- NovaRN: LICENCE UNCLEAR (no LICENSE file visible); 2 stars — [GitHub](https://github.com/Om7035/novarn)
- Expo starter repos with no visible date (Obytes, Rootstrap, toyamarodrigo, ritmillio): maintenance cannot be confirmed — [Obytes](https://github.com/obytes/react-native-template-obytes), [Rootstrap](https://github.com/rootstrap/react-native-template)

### Inferences
- Any repo with no visible last-commit date should be checked on GitHub's commits page before use.
- Roundups were used only as leads. No roundup licence claim was accepted.

### Gaps
- Commit dates were not visible for most repos, so the 2-year rule is unconfirmed.
- Sketch-only and XD-only kits were not checked. Figma Community search was not possible.

## Overall ranking (final)

1. **Educa (Envato Elements)** — best study-app fit with a stated commercial licence; verify terms first. Subscription.
2. **Obytes react-native-template-obytes** — best permissive code base (MIT, Expo Router, NativeWind, i18next). Build onboarding, tabs and dashboard yourself. RTL to add.
3. **Official Expo default template (expo/examples, MIT)** — safest baseline for tabs (native tabs, SDK 58+).
4. **Rootstrap react-native-template (MIT)** — solid engineering setup; screens absent.
5. **PharmaEase (Topmate, $4)** — healthcare visual reference; licence unclear; not a study app.
6. **Memo Free UI Kit** — flashcard-style reference; licence unclear for paid apps.
7. **Open Mushaf Native (MIT)** — Arabic reading reference only; full app.
8. **NovaRN** — dark-mode reference; licence unclear.
9. **expo-rtl (community library)** — RTL helper; licence and maintenance **UNVERIFIED**.

Excluded: rifandani/expo-app (archived).

Unverified and not recommended until checked: EduVerse, ArCode, Medix, toyamarodrigo/expo-router-template, ritmillio/expo-starter-kit, Flatlogic React Native starter, Jolingo, Wordino, Grip Quiz, Qwezy, Medlink, osler, Doctor Appointment kits.

## Caveats
- The Figma Community file list could not be read directly. Re-search it on figma.com/community with terms "flashcard", "quiz", "learning", "healthcare", "dark mode", "RTL" and check each licence on its own page.
- No candidate was confirmed to match the navy #071A33 / teal #00E5BE palette; colours were not visible in fetched content. Theme tokens are easy to replace in NativeWind-based starters (Obytes, Rootstrap, NovaRN).
- Total tool calls used: about 17.

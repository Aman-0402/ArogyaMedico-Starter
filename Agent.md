# Agent.md

Rules and notes for any agent working in this repository. Read this first and keep it up to date.

## What this is

The **Starter** plan (₹5,000) of Arogya Medico: a frontend-only sample website for chemists and medical stores in Uttar Pradesh, shown to shop owners to sell them a website. One made-up chemist in Lucknow is built four ways, one repository for each price plan. This one is white notice sheet, Atkinson Hyperlegible, one green. React 19, TypeScript, Vite 8. English only. No backend. Part of the freelance portfolio (`Aman-0402/freelancer`) and the leads dashboard (`Aman-0402/business`).

- **Live:** https://aman-0402.github.io/ArogyaMedico-Starter/
- **The four plans:** `ArogyaMedico-Starter`, `ArogyaMedico-Basic`, `ArogyaMedico-Business`, `ArogyaMedico-Premium`. The older `ArogyaMedico` repository is only the page that compares them (https://aman-0402.github.io/ArogyaMedico/) and forwards the old addresses.
- This repository holds the Starter plan. The others are `ArogyaMedico-Basic`, `ArogyaMedico-Business`, `ArogyaMedico-Premium`.

## What it holds

Five pages: home, medicines, licence and pharmacist, visit and order, and a printable counter notice with a QR code. A small 3D bottle shows on wide screens.


## Rules

- **Commit and push after every change.** Conventional commits (`feat:`, `fix:`, `content:`, `style:`, `chore:`). No Co-Authored-By trailer.
- Keep `noindex` on every page. No real business names, prices, photos or people. No invented reviews. No online payment. Pictures are drawn in code.
- Never list or take orders for Schedule H1, narcotic, psychotropic or Schedule X medicines. Schedule H items are marked Prescription needed.
- No cure promises, no results claims, no before-and-after. The site is general information, not medical advice.
- Content width at most 1450px. Very good at 390px with a menu button. No sideways scroll from 320 to 2560px. Respect `prefers-reduced-motion`. Phones get a lighter 3D only after the first touch or scroll (`use3DEverywhere`), never at first paint.
- Every source file keeps the `/*! ... */` copyright block (an HTML comment in html). Put it on every new file.
- Format with `npx prettier --no-semi --single-quote --print-width 140` only on files you changed.
- Run `npm test`, `npm run check`, `npm run build` before each push. Preview needs `npx vite preview --base /ArogyaMedico-Starter/`.
- A visually hidden element (`.sr`) inside a `.scroll` table wrapper needs the wrapper to be `position: relative`, or it escapes the clip and widens the page on phones.
- `src/shared` is a copy: the other three plan repositories have the same files. A change there should be made in all four, or noted here as a difference.
- This plan keeps its own look: white notice sheet, Atkinson Hyperlegible, one green. Do not borrow the look of another plan.
- The footer ends with the domain line: "On a real site you buy your own domain, in your own name and with your own ID, for the years you choose. The domain, its renewals and any legal matter about it are yours, not ours." (same meaning as `DOMAIN_NOTE` in the freelancer repo's `src/content/packages.ts`; owner's words, 2026-12-31). Keep it in the footer of every page and in any new demo built from this one.

## Map

| Path | What |
|---|---|
| `index.html`, `404.html` | The page and the not-found page. Both carry `noindex` |
| `src/starter/` | `src/starter/App.tsx` (all five pages), `Bottle3D.tsx` (lazy, wide screens only), `starter.css` |
| `src/shared/data.js` | The made-up shop, licence, pharmacist, rules, stock list (40 items), branches, the four plans and the plan guide text. `CHOOSER_URL` and each plan's `url` are here |
| `src/shared/sitemap.js` | The one list of pages for each plan, the dashboard page and the menus. Plan cards, the plan guide, footers and tests read it |
| `src/shared/logic.js` | Open status, weekly-update check, expiry, search, alternatives, prices, order message, refill plan. Tested in `test/logic.test.mjs` |
| `src/shared/guidebar.tsx`, `guidebar.css` | `GuideBar`: the phone bottom bar on the `#/plan` page (parts of the page, Start, More); a byte-identical copy in each of the four looks |
| `src/shared/tabbar.tsx`, `tabbar.css` | `TabBar`: the phone's bottom section bar and its More sheet (a byte-identical copy in each of the four looks) |
| `src/shared/ui.tsx` | `useNow`, `useRoute`, `QrCode`, `Avatar`, `store`, `use3D` |
| `src/shared/PlanGuide.tsx` | The "What this plan includes" page and the ribbon on top |
| `vite.config.ts` | Base `/ArogyaMedico-Starter/` on build, the content security policy tag, font preloads |
| `recover.ts` | Reloads once by itself if a deploy removed the files an old cached page asks for |

## What the Uttar Pradesh rule asks (December 2026, secondary sources)

The state drug regulator (FSDA) directs every retail pharmacy to run a public website with its name and drug licence number, the licence holder's name and address, the premises address, the pharmacist's name, registration number and picture, and a stock list updated every week. The website address is shown at the billing counter. This plan carries all of it. Written from secondary reports in December 2026; a real shop should read the order itself.

## Making a real shop's site from this

1. Replace everything in `src/shared/data.js` with the shop's real details, licence numbers and pharmacist. Remove "(sample)" labels.
2. Replace the drawn pharmacist (`Avatar`) with the pharmacist's own photo.
3. Update `base` in `vite.config.ts`, the `og:url` and `og:image` links, and the workflow if the repository name changes.
4. Remove `noindex`. Add the shop's real stock list and keep the weekly date honest (the samples show the latest Monday).
5. Where this plan has a dashboard, replace the browser-stored data layer with a real backend before real orders are taken.

## Progress

- 2026-12-30: this plan moved into its own repository, with its own address, workflow and docs. Plan sizes: Starter 5 pages, Basic 12, Business 19 and a dashboard, Premium 23 and a group dashboard. Lighthouse on the built site: accessibility and best practices 100, layout shift 0.
- 2026-12-31: three stock photos on Home (`.photo-band`) and a pharmacist portrait for the licence spots (`Avatar` in `src/shared/ui.tsx` now draws `public/photos/pharmacist.webp`). Photos are Pexels stand-ins credited in `PHOTOS.md`; keep brand names and logos out of frame and keep the footer line that says they are stock images.
- 2026-12-31: phone pass (the owner said most visitors open the site from a phone). `src/shared/phone.tsx` and `phone.css` are a shared copy (Starter, Basic, Premium and Business have identical files; the chooser has no shop kit): `useHeaderHide` (the header slides away on scroll down, returns on scroll up, at the top and on focus; add `hideClass(head)` to the header class and `onFocusCapture={head.show}`), `useSheet` (page behind the menu is locked, Escape closes), `ContactTiles` (call, WhatsApp, directions: at the top of the phone menu sheet and above the footer), `QuickBar` (call, WhatsApp, order or directions pinned to the bottom of a phone), `Plates` and `FootLicence` (licence and registration numbers each in a mono block), and `use3DEverywhere` (3D at once on wide screens with a mouse; on a phone a lighter renderer after the first touch or scroll, so the first paint and Lighthouse stay fast; `lightRenderer()` gives pixel ratio 1.5 and low power). Whole boxes are links: the box gets `kit-card`, its main link gets `stretch`, and a link with a `translate` or `scale` on hover or press would shrink the tap area, so `a.stretch` resets both. Each look's menu sheet rules use `.head nav a` selectors that also hit the tiles, which is why the tile rules are written `.kit-tiles.kit-tiles a`. A column flex menu with `flex-wrap: wrap` and a max height wraps into a second column: set `flex-wrap: nowrap` in the phone block.
- 2026-12-31: lighter first load and a page-change effect. `src/shared/ui.tsx` and `logic.js` were copied over from ArogyaMedico-Premium (the QR library loads on demand, phones no longer probe WebGL, `istParts` is UTC+5:30 arithmetic instead of Intl; see the Premium Agent.md entry for the measurements). Main chunk 295 to 275 KB (the QR library, 21 KB, is its own chunk and loads only on the notice page). The QR SVG is identical to the old one on one port (it encodes the page address, so two ports differ), box still 176 px. `src/shared/pageflow.tsx` and `pageflow.css` are a new shared copy (Starter, Basic and Business; Premium and the chooser do not have it yet): `PageFlow k={route}` wraps the routes inside `main`, and every page after the first opens top-down while it rises a little (a `clip-path` wipe sized in screen heights plus a `transform`, 520 ms on a wide screen and 440 ms under 48rem; no opacity, so contrast checks never see half-faded text; nothing on the first page of a visit, with reduced motion or in print; the page has no clip or transform once it ends). It remounts per page, so the in-page `?cat=` and `?q=` changes do not replay it, and Back and Forward do. What tells it the visitor has moved is a `hashchange` handler added when the file loads, which runs before the app reacts. A page whose code is still loading shows `Wait` (`.pf-wait`, 60svh high) inside it, so the footer does not jump. `useWarm(load)` fetches the lazy pages after the first touch, scroll, key press or mouse move (250 ms later), so a test run that never touches the page never pays for them. Starter has no lazy pages (all five are in `App.tsx`; splitting them would save about 20 KB and was not worth a separate chunk); the 3D bottle was already lazy. Checks: tsc, 21 tests, build, every route at 390 and 1440 pixel-identical to the old build with motion reduced (only the notice QR differs, by port), animation checked on a phone, a desktop and with reduced motion (class, animation name, no overflow, scroll at the top, clip and transform gone afterwards).
- 2026-12-31: going back to the plan chooser has the curtain too. `useCurtain(CHOOSER_URL)` in `src/shared/pageflow.tsx` (called once in `App.tsx`, before any early return) watches plain left clicks on any link to the chooser (the ribbon, the footer line, the plan page button), closes `.pf-curtain` (the chooser's ink colour, a transform from the top of the screen, 260 ms, z-index 300 above the opening screen's 200) and loads the chooser 270 ms later. Reduced motion, new-tab clicks and print follow the link at once, a second click while the curtain is down is ignored, and `pageshow` removes the curtain when Back restores this page from the back-forward cache. Reaching for such a link (pointer, focus or touch) adds one `<link rel="prefetch">` for the chooser, same site only. The links need no marking, so a new link to `CHOOSER_URL` gets it for free. Main chunk grew about 1.3 KB. Checks: tsc, 21 tests, build; ribbon and footer links on a phone, a desktop and with reduced motion (no curtain at rest, one curtain after the click, arrival at the chooser, no errors).
- 2026-12-31: a section bar that stays in view, the same idea as the one on the Business and Premium dashboards. `src/shared/tabbar.tsx` and `tabbar.css` (a byte-identical copy in all four looks; `phone.tsx` and `phone.css` are untouched, so their four-way copies still match) add `TabBar`: on a phone (58rem and narrower) a strip fixed to the bottom with Home, Medicines and Visit, WhatsApp and More. More opens a bottom sheet with the call, WhatsApp and directions tiles, the open status and every page. The sheet lists the five pages in one list. It replaces `QuickBar` and the header's menu button and dropdown, so the phone has one page menu, not two: the header keeps the brand and the call button, and still slides away on scroll down while the bar stays. The sheet takes focus, keeps Tab inside, closes on Escape, the scrim, a link or a move to a wide screen, and gives focus back to More. On a wide screen the header is now always in view (`.kit-hide.kit-hide.is-away` has no transform above 58rem); the header links are unchanged. The old wide header also showed the shop's status line by mistake (the phone sheet's note had no wide-screen rule); that is gone, the status is still in the hero and the footer. The bar is hidden in print. Do not put the bar inside `PageFlow`: its transform would make the fixed bar sit wrong for 440 ms. Checks: tsc, 21 tests, build; every page at 320, 360, 390, 768, 928, 929, 1024, 1440, 1920 and 2560 has no sideways scroll; five 44px or wider tabs with no clipped label at 320; bar bottom equals the viewport bottom; the bar stays when the header slides away; sheet focus, Tab trap, Escape, scrim and link; current-tab mark; text contrast 4.88:1 or more; Playwright WebKit on an iPhone profile. Main chunk grew by about 4 KB.
- 2026-12-31: the bottom bar on the "What this plan includes" page (`#/plan`). The site bar (Home, Medicines, Order) was already there but had nothing to do with that page, so on this route `GuideBar` (`src/shared/guidebar.tsx`, `guidebar.css`, a byte-identical copy in all four looks) takes its place: Pages, Inside and Left out scroll to the three parts of the page and light up as you scroll (an `IntersectionObserver` on each heading's section; none lit while the price block at the top is showing), Start (accent, opens the portfolio's start page in a new tab) and More (a sheet with Back to the sample site, Compare all four plans and, except on Premium, See the next plan). A tab moves focus to the heading and keeps the address at `#/plan`, so Back still leaves the page. It reuses `tabbar.css` (one rule added there so `.tb-go` is accent coloured like `.tb-wa`) and `useSheet`. `App.tsx` renders `route === "plan" ? <GuideBar /> : <TabBar />` outside `PageFlow`, so there is never a second bar. `PlanGuide.tsx` is untouched. Gotcha: Starter has `html { scroll-padding-top: 5rem }`, which added to a `scroll-margin-top` on the sections; the offset is now `html:has(.pg) { scroll-padding-top: 5.5rem }`, the same in all four. Checks: tsc, 21 tests, build; no sideways scroll 320 to 2560; targets 44px or more; current part follows the scroll; sheet focus, Tab trap, Escape, link; one bar on every route; WebKit iPhone; contrast 4.88:1 or more; print hides it; 1440 and 1920 pixel-identical to the build before.

## Copyright header

Every source file starts with the copyright notice from LICENSE (`/*! ... */` in ts, tsx, js, mjs and css; an HTML comment in html). Put the same notice at the top of every new file and never remove it.

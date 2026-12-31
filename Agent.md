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

## Copyright header

Every source file starts with the copyright notice from LICENSE (`/*! ... */` in ts, tsx, js, mjs and css; an HTML comment in html). Put the same notice at the top of every new file and never remove it.

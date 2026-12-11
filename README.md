# am-naval.com

Website of Abdelrahman Mamdouh - Naval Architect. Plain HTML, no build step, hosted on GitHub Pages.

© 2026 Abdelrahman Mamdouh. All rights reserved. See `LICENSE`. No part of this repository may be copied or reused without written permission.

- `index.html` — main site
- `studio/index.html` — Design Studio (am-naval.com/studio/). This file is protected (compressed and scrambled); keep the readable `studio-source.html` on your computer for future edits.
- `signature.html` — email signature page
- `images/` — logo, icons and your pictures

---

## Adding your pictures

You never need to edit code to add pictures. Upload a JPG with the right file name into the right
folder, and it appears on the site automatically. A project with no picture keeps its line drawing.

### How to upload on GitHub

1. Open your repository on github.com and click the `images` folder (then `projects` for project pictures).
2. Click **Add file → Upload files**.
3. Drag your pictures in. The file names must match the list below exactly (lowercase, hyphens, `.jpg`).
4. Click **Commit changes**. The site updates in about a minute.

To replace a picture, upload a new one with the same name. GitHub replaces the old file.

### Picture sizes

| Picture | Folder and name | Size |
|---|---|---|
| Large picture at the top of the homepage | `images/hero.jpg` | about 2400 × 1000 px, wide |
| The 9 highlight cards, in order | `images/projects/featured-1.jpg` … `featured-9.jpg` | about 1600 × 800 px |
| Any project in the register | `images/projects/<name>.jpg` (list below) | about 1600 px wide |

Keep each file under about 500 KB so the site stays fast. Export at JPG quality 80. Most rendering software can do this,
and squoosh.app can compress any picture for free.

**Highlight cards order:** 1 Steel motor yacht, Rasheed · 2 Superyacht concept · 3 Catamarans · 4 Floating crane FEA ·
5 Hydrofoil catamaran · 6 Landing barges & craft · 7 Interceptors & electric RIB · 8 Boat building factory · 9 ROVs

In the register, a project with a picture gets a small icon next to its name. Clicking the name opens the picture full size.

### Register picture names (upload into `images/projects/`)

**Yachts & leisure craft**

- Steel motor yacht, Rasheed (34 m) → `steel-motor-yacht-rasheed-34-m.jpg`
- Superyacht concept (60 m) → `superyacht-concept-60-m.jpg`
- Motor yacht (65 m) → `motor-yacht-65-m.jpg`
- Superyacht (80 m) → `superyacht-80-m.jpg`
- Cruising catamaran (46 ft) → `cruising-catamaran-46-ft.jpg`
- Cruising catamaran (54 ft) → `cruising-catamaran-54-ft.jpg`
- Cruising catamaran (80 ft) → `cruising-catamaran-80-ft.jpg`
- Leisure boats, 16 designs → `leisure-boats-16-designs.jpg`
- Aluminium pleasure boat, twin inboard pod drives (10 m) → `aluminium-pleasure-boat-twin-inboard-pod-drives-10-m.jpg`
- Centre console (9 m) → `centre-console-9-m.jpg`
- Cabin design for a centre console boat → `cabin-design-for-a-centre-console-boat.jpg`
- Arabian sailing boat (12 m) → `arabian-sailing-boat-12-m.jpg`
- Hydrofoil catamaran → `hydrofoil-catamaran.jpg`
- Catamaran (17 ft) → `catamaran-17-ft.jpg`
- Electric boat (6.5 m) → `electric-boat-6-5-m.jpg`
- Electric HDPE boat (5 m) → `electric-hdpe-boat-5-m.jpg`
- HDPE boat (20 ft) → `hdpe-boat-20-ft.jpg`
- High-speed aluminium boat (2 m) → `high-speed-aluminium-boat-2-m.jpg`
- Kayak → `kayak.jpg`
- Floating home → `floating-home.jpg`
- House Ama (8 m) → `house-ama-8-m.jpg`
- Architectural concept boat → `architectural-concept-boat.jpg`

**Commercial & workboats**

- Oil tankers, 3 vessels → `oil-tankers-3-vessels.jpg`
- General cargo ship sections → `general-cargo-ship-sections.jpg`
- Passenger supply vessel (30 m) → `passenger-supply-vessel-30-m.jpg`
- Pilot boat (14 m) → `pilot-boat-14-m.jpg`
- Landing barges, 6 designs → `landing-barges-6-designs.jpg`
- Landing craft (8 m) → `landing-craft-8-m.jpg`
- Workboats, 4 designs → `workboats-4-designs.jpg`
- Workboat (5 m) → `workboat-5-m.jpg`
- Small craft fleet, 11 boats (4–9.6 m) → `small-craft-fleet-11-boats-4-9-6-m.jpg`
- Pontoon (24 m) → `pontoon-24-m.jpg`
- Service boat → `service-boat.jpg`
- Barge bottom structure → `barge-bottom-structure.jpg`

**Patrol, special & model craft**

- Interceptors, 2 designs → `interceptors-2-designs.jpg`
- Interceptor (10 m) → `interceptor-10-m.jpg`
- Electric RIB (6 m) → `electric-rib-6-m.jpg`
- Aluminium firefighting RIB (10 m) → `aluminium-firefighting-rib-10-m.jpg`
- Riverine boat (8 m) → `riverine-boat-8-m.jpg`
- DDG-1000 Zumwalt RC model → `ddg-1000-zumwalt-rc-model.jpg`
- RC boat → `rc-boat.jpg`

**Subsea & autonomous**

- ROVs, 3 designs → `rovs-3-designs.jpg`
- Semi-submersible geological survey drone → `semi-submersible-geological-survey-drone.jpg`

**Analysis & case studies**

- Floating crane case study (Hyundai crane) → `floating-crane-case-study-hyundai-crane.jpg`
- Sailing yacht bulb keel case study → `sailing-yacht-bulb-keel-case-study.jpg`
- Graduation project → `graduation-project.jpg`

**Marine equipment & outfitting**

- HDPE floating dock → `hdpe-floating-dock.jpg`
- Dredge head → `dredge-head.jpg`
- Lifting framework → `lifting-framework.jpg`
- Machinery trailer → `machinery-trailer.jpg`
- Door ramp → `door-ramp.jpg`
- Fuel tank → `fuel-tank.jpg`
- Gondola → `gondola.jpg`
- Ship grill → `ship-grill.jpg`
- Yacht outfitting items → `yacht-outfitting-items.jpg`
- Dining table for a vessel → `dining-table-for-a-vessel.jpg`
- Watertight doors → `watertight-doors.jpg`
- Marine aluminium stairs → `marine-aluminium-stairs.jpg`
- Shipping container approval → `shipping-container-approval.jpg`

**Facilities**

- Boat building factory with procurement (1,000 m²) → `boat-building-factory-with-procurement-1-000-m.jpg`

---

## Editing projects

In `index.html`, find `const PROJECTS`. Each line is one project:

`['category', 'Project name', 'size', 'scope letters', 'other']`

Scope letters: m = 3D model, r = render, g = general arrangement, s = structure, t = stability, c = CFD, f = FEA.
End a name with ` *` to mark it in progress. If you rename a project, its picture name changes too.

## Contact form and Design Studio sending

Both forms send through your own Google Apps Script sender. Its code (`Code.gs`) is in your private source zip,
not in this repository. Your email address is set inside that script only.

The website only needs the sender's web address, pasted once into `form-config.js`:

`window.AM_FORM_ENDPOINT = 'https://script.google.com/macros/s/…/exec';`

The Design Studio attaches the general arrangement sheet to the email as a PNG.

## Email signature

Open am-naval.com/signature.html, click **Copy signature** and paste into Yahoo Mail:
Settings → More settings → Writing email → Signature.

## Putting the site online (GitHub Pages)

1. Create a **public** repository on github.com and upload everything in this folder (keep the folders).
2. Settings → Pages → Deploy from a branch → `main`, folder `/ (root)` → Save.
3. Custom domain: `am-naval.com` (the `CNAME` file sets this).
4. At your domain registrar, add these DNS records (remove old A records for `@` first):

| Type | Host | Value |
|---|---|---|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | YOUR-GITHUB-USERNAME.github.io |

5. When GitHub shows the domain as verified, tick **Enforce HTTPS**.

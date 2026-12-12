# Handover: fiber / transceiver cleaning explainer video

You are picking up a project from another AI session. Read this file first, then `index.json`.

## 1. What the project is

The owner is building an **explainer video on how to clean optical transceivers and fiber connectors**.
The previous session's job was only to collect source material: pictures and documentation of the
cleaning kits sold by AddOn Networks and ProLabs (sister brands, both Amphenol), plus pictures of
transceivers and cabling to use as visuals.

That collection is done and lives in this repository. **Nothing about the video itself exists yet** —
no script, storyboard, shot list, voice-over or edit. That is the open work.

Things the owner has not specified, so ask rather than assume:
- target audience (field technicians, data-centre staff, customers, internal training)
- length, format and tone of the video
- whether it is branded AddOn, ProLabs, both, or neutral
- whether the video is animated from stills, or stills are cutaways in live footage

## 2. What is in this repo

Repo: `https://github.com/TPFLegionaire/cleaning-project` (public, branch `main`).
Raw file base: `https://raw.githubusercontent.com/TPFLegionaire/cleaning-project/main/`

| Path | What it is |
|---|---|
| `index.json` | Machine-readable manifest. 69 entries, one per SKU or article: `brand`, `category`, `id`, `path`, and lists of `images`, `documents` (PDF), `text`. All paths repo-relative. **Start here.** |
| `SOURCES.csv` | `file, source_url, found_on_page` — origin URL of each downloaded file. |
| `README.md` | Human overview and gap list. |
| `AddOn/`, `ProLabs/` | The assets, same sub-layout in both (below). |

Sub-layout under each brand:

| Folder | Contents |
|---|---|
| `01_cleaning-kit/<SKU>/` | Product photos (`*_View1..8.jpg`), datasheet PDF where one exists, `product-page.txt` (AddOn only) |
| `02_how-to-guides/<article>/` | `article.txt` (page text + embedded video link), images, `page-printout.pdf` (browser print of the live page) |
| `03_transceivers/<SKU>/` | Photos, datasheet PDF, `product-page.txt` |
| `04_cables/<SKU>/` | Photos, datasheet PDF where one exists, `product-page.txt` |
| `ProLabs/05_brochures/` | O-Band solutions guide (general brochure, not cleaning-specific) |

Totals: 432 images, 55 PDFs, 59 text files. AddOn photos are 2000x2000 JPEG on white;
ProLabs photos are 1000x1000 JPEG on white. One 1920x1080 video still of a technician using an
inspection scope is at `AddOn/02_how-to-guides/how-to-clean-fiber-optic-transceivers/C0108.00_01_36_10.Still003.png`.

## 3. The cleaning content (from the vendors' own articles)

Both vendors publish essentially the same procedure. Full text is in the four `article.txt` files; summary:

**Why clean:** dust and dirt build up on connector end faces and inside the transceiver's optical port,
causing data disruptions, optical impairments (attenuation) and damage to the fiber core.

**Tools named in the procedure:** connector cleaning tips (gel-tipped sticks), a one-click fiber
optical cleaner, a fiber end-face inspector.

**Procedure (transceiver port):**
1. Inspect the transceiver connector end face with the end-face inspector.
2. Insert a connector cleaning tip into the port; the gel picks up most of the dirt.
3. Insert the one-click cleaner and click once; its microfiber end removes the rest.
4. Inspect again. Repeat steps 2–3 until the inspector shows nothing.

The articles note the process varies slightly by transceiver form factor.

**Kit contents** (suffix `-AO` = AddOn, `-C` = ProLabs; descriptions are from the vendor pages):

| Base SKU | Item | Vendor-stated detail |
|---|---|---|
| `CLEANING-KIT` | Complete kit | Click cleaners, 100 cleaning sticks, cassette, microscope, soft case |
| `FOCLNR-PP125` | Click cleaner, 1.25 mm | For LC/MU connectors |
| `FOCLNR-PP250` | Click cleaner, 2.5 mm | For SC/ST/FC connectors |
| `FOCLNR-STK50` / `STK100` | Transceiver cleaning sticks | ESD-safe, adhesive soft tip; 50 or 100 pcs |
| `FOCLNR-CT500` | Cleaning cassette | Anti-static microfiber belt, 500 uses, for connector end faces |
| `FOCLNR-CT500-SPARE` | Replacement reel for the cassette | |
| `FOSCOPEBATT-24` | Simplex fiber microscope | 200x/400x, battery powered |
| `FOPROBETIP-600P` | USB inspection probe | 400x, digital imaging; sold separately |
| `SCK-SS-MPO` | MPO cleaner | Not described in the kit articles; product pages only |
| `CLEANINGKIT-SOFTCASE` | Canvas soft case | 11"x7"x6"; no product page on either site |

Everything in this section is the vendors' wording, not independently verified. The repo contains
**no industry-standard material** (e.g. IEC 61300-3-35 end-face inspection criteria) and nothing on
laser eye safety or dry-versus-wet cleaning. If the video needs those, they must be sourced separately.

**Vendor videos** (YouTube, not downloaded, not reviewed by the previous session):
- AddOn, cleaning kit: https://www.youtube.com/watch?v=OMcY3bIOHJ8
- AddOn, how to clean a transceiver: https://www.youtube.com/watch?v=51pqmaTD8Hw
- ProLabs, cleaning step by step: https://www.youtube.com/watch?v=1Q_xps70s3c
- ProLabs, cleaning toolkit: https://www.youtube.com/watch?v=-XWRx49woBM

## 4. Transceiver and cable visuals available

The specific models were chosen by the previous session as a representative spread; the owner did not name any.

- **Transceivers (13 per brand, Cisco-compatible part numbers):** SFP (GLC-SX-MMD, GLC-LH-SMD),
  SFP+ (SFP-10G-SR, SFP-10G-LR), SFP28 (SFP-25G-SR-S), QSFP+ (QSFP-40G-SR4, QSFP-40G-LR4),
  QSFP28 (QSFP-100G-SR4-S, QSFP-100G-LR4-S), QSFP-DD (QDD-400G-DR4-S, QDD-400G-FR4-S), OSFP 800G, XFP.
  Each has 8 views and a datasheet. Useful contrast for the video: LC duplex ports (SR/LR) versus MPO ports (SR4/DR4).
- **AddOn cables:** LC-LC OM3/OM4/OS2, SC-LC, APC LC, ST-LC patch cables (1–2 views each), two 800G OSFP AEC/DAC cables (8 views each).
- **ProLabs cables:** SFP+ and QSFP28 DAC and AOC (8 views each), APC LC and ST-LC patch cables (2 views each).

## 5. Known gaps and quirks

- **No photos** for four ProLabs patch cables (`C-LC-LC-1M5OM4-GN`, `C-LC-LC-1M9SMF-OE`, `C-SC-LC-1M9SMF-BE`,
  `C-MPO-4LC10M5OM4-1MBO-GN`): the site shows a placeholder. Their folders hold text only.
- **No MPO trunk/patch cable photo from either brand**, and no AddOn Cisco-style SFP+/QSFP28 DAC or AOC — those product pages were not located.
- **ProLabs `CLEANING-KIT-C`** has one product photo only; AddOn's kit has seven.
- **ProLabs toolkit article:** five of its eight inline images are broken links on the live site, so only three were saved.
- **Missing datasheets:** `FOCLNR-CT500-SPARE-AO`, `FOPROBETIP-600P-AO`, `FOCLNR-STK100-C`, `FOCLNR-CT500-SPARE-C`, `FOPROBETIP-600P-C`.
- **ProLabs kit folders have no `product-page.txt`:** their product-page URLs were not found; images and datasheets were fetched by SKU pattern.
- **Filename quirk:** some AddOn images carry a generic base part number instead of the SKU
  (e.g. `SCK-PT-LC-01_View*.jpg` inside `FOCLNR-STK50-AO/`, `LC-LC-MM-AA_View*.jpg` inside `ADD-LC-LC-1M5OM4/`).
  Use the folder name or `index.json` `id`, not the filename, to identify the product.
- **`SOURCES.csv` is slightly incomplete:** the four `page-printout.pdf` files and the `*.txt` files are not listed
  (their source URL is the first line of each `.txt`). A few ProLabs rows appended late may lack CSV quoting.
- **`product-page.txt` files are raw text dumps** of the page, including navigation and boilerplate. Extract what you need; do not quote them wholesale.
- Only `View1` of each product was looked at by a human-equivalent check (nine images spot-checked in total). Other views were not individually inspected.

## 6. How to fetch more assets

Both sites sit behind an allowlist in the previous environment; you may need the same hosts allowed:
`www.addonnetworks.com`, `www.prolabs.com`, `addon.imgix.net`, `addons3.imgix.net`, `s3.us-west-2.amazonaws.com`.

**AddOn** (server-rendered, plain HTTP GET works):
- Product page: `https://www.addonnetworks.com/products/<category>/<vendor>/[<form-factor>/<speed>/]<sku-lowercase>`
  - e.g. `/products/test-equipment/industry-standard/cleaning-kit-ao`
  - e.g. `/products/transceivers/cisco/sfpplus/10gbase/sfp-10g-sr-ao` (note `sfpplus`, `qsfpplus`, not `sfp+`)
  - e.g. `/products/patch-cables/industry-standard/add-lc-lc-1m5om4`
  - categories seen: `transceivers`, `patch-cables`, `dacs-aocs`, `test-equipment`, `network-accessories`
- Product pages are not in the sitemap. Find them from category pages (`/products/<category>`, `/products/transceivers/<vendor-or-form-factor>`).
- Full-resolution photos and the datasheet PDF are linked in the page HTML on `s3.us-west-2.amazonaws.com/configurator.computer/55/...`. The path contains a numeric product ID, so it must be read from the page, not guessed. Strip the query string to get the original image.
- Article images are on `addon.imgix.net/uploads/...`.

**ProLabs** (JavaScript-rendered; a plain GET returns a shell, use a headless browser for page content):
- Product page slugs are listed in `https://www.prolabs.com/sitemap.xml` (57 sub-sitemaps, about 138k URLs across both sites). Site search did not work headlessly.
- Photos by SKU, no page needed: `https://www.prolabs.com/images/product/large/<SKU>_View<N>_1000x1000.jpg` (N = 1..8; 404 when a view does not exist).
- Datasheets: `https://www.prolabs.com/Datasheets/<SKU>_datasheets_EN.pdf` for transceivers and cables; `https://www.prolabs.com/Datasheets/<SKU>.pdf` for the cleaning-kit SKUs.
- Article images: `https://www.prolabs.com/images/downloads/src3/uploads/<file>`.

## 7. Constraints

- **Copyright:** every image and PDF here is AddOn's or ProLabs' marketing material. The owner was told to get
  permission before publishing them in a video, and that a public repo republishes them. Whether permission
  exists is unknown — confirm with the owner before producing anything for release.
- Do not present the vendor claims in section 3 as verified technical fact.
- Do not put the owner's personal details into requests to outside services.

## 8. Suggested next steps

1. Get the open questions in section 1 answered.
2. Draft the script around the four-step procedure, extended to connector end faces (cassette, click cleaner), which the transceiver articles do not cover step by step.
3. Build a shot list mapping each script beat to files via `index.json`.
4. Decide whether to fill the gaps in section 5 (MPO cable photo, industry-standard inspection criteria, safety notes).

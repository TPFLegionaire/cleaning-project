# Fiber / transceiver cleaning — reference asset pack

Downloaded 2026-11-28 from addonnetworks.com and prolabs.com (and the CDNs those pages load from).
Another AI picking this up: read `HANDOVER.md` first. Every file's origin URL is listed in `SOURCES.csv`. Agents: start with `index.json` (one entry per SKU/article with image, PDF and text paths).

## Layout (same under `AddOn/` and `ProLabs/`)
- `01_cleaning-kit/<SKU>/`   product photos (AddOn 2000x2000, ProLabs 1000x1000), datasheet PDF, page text
- `02_how-to-guides/`        cleaning articles: text, images, and a PDF printout of each page
- `03_transceivers/<SKU>/`   SFP, SFP+, SFP28, QSFP+, QSFP28, QSFP-DD, OSFP, XFP (Cisco-compatible samples)
- `04_cables/<SKU>/`         LC/SC/ST/APC patch cables, MPO breakout, DAC/AOC/AEC
- `ProLabs/05_brochures/`    O-Band solutions guide

## Kit contents (both brands, suffix -AO = AddOn, -C = ProLabs)
CLEANING-KIT (full kit) · FOCLNR-PP125 (1.25mm click cleaner, LC/MU) · FOCLNR-PP250 (2.5mm, SC/ST/FC)
· FOCLNR-STK50 / STK100 (transceiver cleaning sticks) · FOCLNR-CT500 (cassette) · FOCLNR-CT500-SPARE (reel)
· FOSCOPEBATT-24 (200x/400x microscope) · FOPROBETIP-600P (USB inspection probe) · SCK-SS-MPO (MPO cleaner)

## Vendor videos (not downloaded — YouTube)
- AddOn, cleaning kit:            https://www.youtube.com/watch?v=OMcY3bIOHJ8
- AddOn, how to clean a transceiver: https://www.youtube.com/watch?v=51pqmaTD8Hw
- ProLabs, cleaning step-by-step: https://www.youtube.com/watch?v=1Q_xps70s3c
- ProLabs, cleaning toolkit:      https://www.youtube.com/watch?v=-XWRx49woBM

## Known gaps
- ProLabs: no datasheet found for FOCLNR-STK100-C, FOCLNR-CT500-SPARE-C, FOPROBETIP-600P-C, SCK-SS-MPO-C;
  no assets at all for CLEANINGKIT-SOFTCASE-C; 5 images on the toolkit article are broken links on the site itself.
- ProLabs patch cables C-LC-LC-*, C-SC-LC-*, C-MPO-4LC* have no product photo on the site (placeholder only) — text only.
- AddOn soft case (CLEANINGKIT-SOFTCASE-AO) has no product page; it appears in the kit photos.
- Some AddOn image filenames use a generic/base part number (e.g. SCK-PT-LC-01 for FOCLNR-STK50-AO) — that is how the site names them.

## Usage rights
These are the vendors' copyrighted marketing assets. Get permission from AddOn / ProLabs (both Amphenol) before publishing them in a video.

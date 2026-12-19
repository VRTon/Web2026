# VRTon Website - Asset Directory

This directory contains all the assets for the VRTon website.

## Required Assets

### Logo
- `logo.webp` - Main VRTon logo (recommended size: 180x180px or higher resolution)

### Event Images
**2023 Event:**
- `event-2023-1.webp`
- `event-2023-2.webp`
- `event-2023-3.webp`

**2024 Event:**
- `event-2024-1.webp`
- `event-2024-2.webp`
- `event-2024-3.webp`

**2025 Event:**
- `event-2025-1.webp`
- `event-2025-2.webp`
- `event-2025-3.webp`

**2026 Event**
- 25 landscape photos in capture order, numbered 1–20 and 22–26.
- `event-2026-20.webp` is the group photo used for the event page and cards.

## Image Specifications

- **Logo**: WebP format with transparent background
- **Event Images**: Landscape orientation recommended (4:3 or 16:9 aspect ratio)
- **Format**: WebP
- **Quality**: High resolution for retina displays

## Notes

The homepage uses the default logo in both themes.

`2026/Manual de Marca/` contains the editable brand sources. The ready-made ZIPs
`downloads/VRTon-brand-kit-2026.zip` and
`downloads/VRTon-2026-posters-promocionales.zip` are served directly from
`/assets/downloads/`. Replace these files when updating the downloadable packs;
the build does not generate archives. The unpacked brand and poster source
directories are excluded from the published site. `shapes/` contains the four unchanged
SVG exports used as CSS masks by the homepage.

`thumbnails/` contains display variants for the homepage, event archive, galleries,
community logos, Resources, and Links. Responsive photographs have 480/960px
variants, plus 1920px versions for event headers. `_includes/responsive-image.html`
provides their shared `srcset` markup. Community logos retain enough resolution
for the circular homepage crops and contained archive logos.

The full-size originals remain available when opening gallery photos and in the
download kits. Metadata also retains the original image URLs. Regenerate variants
with `python scripts/prepare_home_images.py` (requires Pillow locally; no new build
or browser dependency). The homepage uses the lossless 280px
and 560px logo variants. Decorative hearts reuse low-priority event previews.
Run the generated-site check after adding
images: it also validates every `srcset` URL and gallery original.

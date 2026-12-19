# VRTon website

Bilingual Jekyll site. Edit shared styles in `styles.scss`; Jekyll compiles them
to compressed `/styles.css` using Dart Sass. Page behavior lives in `script.js`,
and translations live in `_data/i18n/{es,en}.yml`.

The VRTon 2027 homepage uses the default logo and directs visitors to Discord.
Leave event dates empty in `_data/site.yml` until confirmed. Both dates are
required for Event structured data. The current `/schedule/` points to the empty
2027 entry in `_data/schedule.yml` until activities are published.

## Edition archive

`_data/events.yml` stores each edition's published total, beneficiary, communities
and volunteer credits. The 2026 entry preserves **USD 3,339** raised for
Teletón Chile, the team, participating communities, dates and group photo
as `cover`. Its `images` list links to the 25 photos in chronological order.
The gallery uses WebP copies and responsive previews. The original VRChat PNG
captures stay local. The archive is available at `/events/2026/` and
`/schedule/2026/` in both languages.

## Donations

The donation guide lives at `/donar/` and `/en/donar/`. In `_data/site.yml`, set
`current_event.donation_url` to the confirmed official donation URL, and set
`donation_start_date` and `donation_end_date` to ISO 8601 timestamps including
the UTC offset. These dates are independent of the event dates. The start is
inclusive; the end is exclusive. Leave unknown values empty. The donation instructions and
receipt submission are hidden until the official URL is set. Review the
beneficiary and portal instructions in both languages before enabling them.

The page shows a countdown before opening, the official donation button while
open (only when its URL is configured), and a closed notice afterward. Receipt
submission through the shared `community.discord` link remains available.
Missing or invalid dates show a pending notice with no donation button. The
browser checks the period on load, every second and when returning to the tab;
JavaScript is required for current availability. ES/EN copy is in `donate_page`
in the translation files.

## Build and check

```powershell
docker compose build
docker compose run --rm -e JEKYLL_ENV=production jekyll bundle exec jekyll build
python scripts/check_site.py
node scripts/check-schedule.cjs
```

Docker and CI use Ruby 4.0. A local build requires Bundler, Node.js (for the
JavaScript minifier). `Gemfile.lock` records the
dependency versions for Linux and Alpine.

Images and downloads are shared between languages at `/assets/`. The ready-made
brand kit and promotional poster ZIPs are stored in `assets/downloads/` and served
directly. Replace those ZIPs when updating the packs; the build copies them without
generating archives. Their links are configured in `_data/resources.yml`.
The original brand and poster folders stay in the repository; their downloadable
archives are published instead of duplicating all source files in the site.

The generated-site check validates local links, fragments, IDs, CSS resources,
responsive image candidates and original gallery images.
The schedule check covers timezone conversion and Chilean daylight saving.
Browser checks and a deployed Lighthouse run are separate from these checks.

## Team page

The team page lives at `/equipo/` and `/en/equipo/`. Edit `_data/team.yml` to
add directors, deputy directors, artists, and affiliated creators/sellers. Each person
has a public `name`, a translated `role` (`es` / `en`), and a `photo` path. Use
square photos, ideally 480 × 480 px; a missing photo displays the VRTon logo.
For logos, set `logo: true` to display the complete image on a dark background,
preserving transparent white artwork and avoiding cropping.
The `volunteers` list contains names only. Empty categories show a translated
pending message; historical rosters are not reused as the current team.

Directors and deputy directors stay visible across editions. The year in
`team.yml` controls the artists, affiliates and volunteer list.
Replace the 2026 roster before changing its year. For 2027 collaborators, add
`_data/communities_2027.yml` following the 2026 format. The homepage, team and
schedule templates look up the community catalogue for the relevant year.
Use `thumbnail` for an existing smaller logo, or `logo` for the original. Leave
`logo` empty when no file is available. Avoid checking `site.static_files` in
localized templates: Polyglot excludes shared assets while processing English.

Display image variants are committed under `assets/thumbnails/`. After changing
event photos, community logos or brand previews, install Pillow locally and run
`python scripts/prepare_home_images.py`. Jekyll does not need Pillow. Keep gallery
`data-gallery-image` paths and downloadable archives pointed at the originals.

Schedule activities in `_data/schedule.yml` can optionally include
`communities: ["Copa Cabana", "JugandoConL4g"]`. Use exact names from
the corresponding `_data/communities_YEAR.yml`. Each matching community appears as a circular logo
on the right of the card, using its `thumbnail` or falling back to `logo`.
Omit `communities` for cards without logos.

# Direction Physiotherapy — design preview

Watermarked design preview of a refreshed site for **Direction Physiotherapy**, Better
Health, 183 Walnut Ave, Mildura VIC 3500.

- **Live preview:** https://cremasc0.github.io/direction-physiotherapy/

> **This deployment is a design demonstration, not a live site.** It is not operated by,
> endorsed by, or affiliated with the practice. The practice information shown is drawn
> from the practice's publicly listed website. Watermarks, a `noindex` directive and a
> footer disclaimer are in place to make the demo nature clear.

## Demo mode

| Where | What it does |
| --- | --- |
| `<head>` | `[DEMO]` title prefix; `noindex, nofollow, noarchive, nosnippet, noimageindex` |
| Banner | Green bar above the header. Sits in normal flow, so it scrolls away and leaves the sticky header unobstructed |
| Overlay | Fixed, tiled `DEMO / DESIGN PREVIEW` watermark at 5.5% opacity, `pointer-events: none` so forms stay usable |
| Print | Flattened banner plus the watermark, since this page has no isolated print form |
| Footer | Disclaimer naming the demo nature and the source of the practice information |

### Copyright position

The design is retained by its author, not signed over to the practice:

> Design preview © 2026 Jenson Cremasco. The design, code and assembly of this page are
> supplied for evaluation only. They are not licensed for use, publication or
> redistribution until an engagement is agreed in writing.

The practice's name and the factual information about the practice remain the practice's
own.

### Removing demo mode

Search for `[DEMO LAYER` and delete all four blocks, then drop the `<meta name="robots">`
tag and the `[DEMO]` prefix in `<title>`.

## What was aligned to directionphysio.com.au

The supplied file was a template with bracketed placeholders throughout. Every placeholder
was replaced with information published on the practice's current site:

| Area | Content now shown |
| --- | --- |
| Hero | Physiotherapy in Mildura since 2003; conditions treated; WorkCover (all states), DVA, TAC, Medicare (EPC) and private patients; HICAPS |
| Facts strip | Phone (03) 5021 5569 · 183 Walnut Ave, Mildura VIC 3500 · by appointment |
| Services (6) | Manual physiotherapy · Therapeutic exercise prescription · Clinical Pilates & core stabilisation · Hydrotherapy · Sporting, musculoskeletal & spinal injuries · Pre and post-surgical rehabilitation |
| About | Steven Wilmann: in Mildura since 2003, private practice, qualifications in manual and exercise physiotherapy techniques, involvement with district sporting and fitness clubs |
| Contact | Better Health, 183 Walnut Ave, Mildura VIC 3500 · (03) 5021 5569 · fax (03) 5023 3158 · steven@directionphysio.com.au · by appointment |
| Booking | "Book Online" replaced with "Call to book", because the practice has no online booking system |

### Changes made for accuracy

- **"Book Online" removed.** The template had four booking CTAs and a booking-URL field. The
  practice takes appointments by phone or email only, so a booking button would have been a
  false promise.
- **Opening hours.** Not published anywhere on the live site, so the page says "By
  appointment" rather than inventing times.
- **Build controls hidden.** The template shipped an "Upload exact logo" button, an "Edit
  text slots" mode, per-service "Remove" buttons, photo upload/remove controls and a "Download
  SVG" link. All are hidden so they do not appear over the finished design.

## Assets

| File | Source |
| --- | --- |
| `assets/logo.png` | The supplied logo (419×77, transparent). Used in the header and footer; the template's inline vector approximation is hidden |
| `assets/headshot.png` | The supplied headshot. It is **pixel-identical** to `directionphysio.com.au/images/steven.jpg`, so it is genuinely Steven Wilmann. The source is only 110×147, so it is upscaled 3× (330×441) with a light unsharp pass for the 3:4 About frame — soft at that size, and worth replacing with a larger original |

The hero's 4:5 clinic photograph has no source on the practice's site, so it is left as a
labelled plate rather than filled with a low-resolution stock image.

## Still worth confirming with the practice

- Whether they want online booking added (nothing on the current site supports it).
- Opening hours, if they are willing to publish them.
- A higher-resolution photograph of Steven, and a clinic/interior photo for the hero.

## Deployment

Hosted with **GitHub Pages** from the `main` branch, repository root.

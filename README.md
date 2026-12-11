# mns-media

Single source of truth for Mars Network Services and Mara marketing media. Buffer, the sites, email and Canva pull files from here by URL, so a URL in this repo is a published, stable address.

Raw URL pattern: `https://raw.githubusercontent.com/marsnetwork90/mns-media/main/<folder>/<file>`. The same paths serve through Cloudflare Pages at `https://media.themarsnetwork.com/<folder>/<file>` (and `https://mns-media.pages.dev/...`), with correct content types, long-lived caching and CORS from the `_headers` file. Prefer the media.themarsnetwork.com URL on the sites and in email; either works in Buffer and Canva.

Mara lobby, kiosk and industry images are AI-generated environments with real product screens composited on; nothing shows an invented interface.

## Rules

Filenames are lowercase with hyphens and no spaces, and they never change. Never overwrite a file with different content under the same name, because Buffer and the sites cache by URL; add a version suffix such as `-v2`, commit the new file, and update the table here. Only finished, publishable files live in this repo. Captures, plates, narration, masks and build scripts stay in the project folder.

Cloudflare Pages rejects any file over 25 MiB, so keep every file under that; re-encode video if needed.

Brand: Outfit typeface, navy `#1B2B4A`, red-orange `#E8452B`. See `_Shared/brand-assets.md` in the project for full rules.

## mara/video

Finished cuts only. Captures, plates, narration, masks and build scripts stay in the project folder.

| File | What it is | Where it is used | Raw URL |
|---|---|---|---|
| `mara-demo-60s.mp4` | Mara product demo, 62 s, 1920x1080 landscape. SUPERSEDED 2026-10-06: its end card says "From $349/month", which is no longer the price | Already-published 9/14 posts only. Do not attach to anything new; use mara-demo-60s-v2.mp4 | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/video/mara-demo-60s.mp4 |
| `mara-hook-vertical-25s.mp4` | Short hook cut, 25 s, 1080x1920 vertical | Instagram Reels, Facebook Reels and Stories | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/video/mara-hook-vertical-25s.mp4 |
| `mara-explainer-90s-v2.mp4` | Full explainer, 97 s, 1920x1080 landscape, 20.6 MiB. SUPERSEDED 2026-10-06: says "Hardware, setup, and support included, from $349 a month", which is no longer true | Nothing new; use mara-explainer-90s-v3.mp4 | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/video/mara-explainer-90s-v2.mp4 |
| `mara-demo-60s-v2.mp4` | Mara product demo v2, 69 s, 1920x1080 landscape, 20.7 MiB. Public tier pricing: "Lobby kiosk from $449/month. Hardware included." and "Phone answering from $199/month." | Facebook feed, YouTube, sales email. Never LinkedIn (no pricing on the page) | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/video/mara-demo-60s-v2.mp4 |
| `mara-demo-60s-v2-linkedin.mp4` | Same demo without any pricing, 61 s, 1920x1080 landscape, 18.3 MiB | LinkedIn company page | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/video/mara-demo-60s-v2-linkedin.mp4 |
| `mara-explainer-90s-v3.mp4` | Full explainer v3, 105 s, 1920x1080 landscape, 22.3 MiB. Pricing beat: lobby kiosk from $449 with hardware and support, phone answering from $199 | Site explainer section, YouTube, sales follow-up email | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/video/mara-explainer-90s-v3.mp4 |
| `mara-phone-spot-vertical-41s.mp4` | Phone answering spot, 41 s, 1080x1920 vertical. Mara on camera (HeyGen, kiosk look), closes on "Phone answering starts at $199 a month" | Facebook and Instagram Reels, Meta ad creative | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/video/mara-phone-spot-vertical-41s.mp4 |
| `mara-phone-spot-vertical-40s-linkedin.mp4` | Same phone spot without pricing, closes on "No kiosk needed. Come hear me answer.", 40 s, 1080x1920 | LinkedIn company page | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/video/mara-phone-spot-vertical-40s-linkedin.mp4 |
| `mara-faq-ai-vertical-16s.mp4` | Ask Mara: "Do callers know you're an AI?", 16 s, 1080x1920, no pricing | Any channel, LinkedIn included | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/video/mara-faq-ai-vertical-16s.mp4 |
| `mara-faq-unknown-vertical-18s.mp4` | Ask Mara: "What if you don't know the answer?", 18 s, 1080x1920, no pricing | Any channel, LinkedIn included | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/video/mara-faq-unknown-vertical-18s.mp4 |
| `mara-faq-kiosk-vertical-15s.mp4` | Ask Mara: "Do I need the kiosk?", 15 s, 1080x1920, no pricing | Any channel, LinkedIn included | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/video/mara-faq-kiosk-vertical-15s.mp4 |
| `mara-faq-kiosk-vertical-17s-fb.mp4` | Ask Mara: "Do I need the kiosk?" with the "Phone plans start at $199 a month" tag, 17 s, 1080x1920 | Facebook and Instagram only | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/video/mara-faq-kiosk-vertical-17s-fb.mp4 |
| `mara-faq-spanish-vertical-11s.mp4` | Ask Mara: "¿Habla español?", 11 s, 1080x1920, no pricing (on-screen note: Spanish on every kiosk plan and on Phone Pro) | Any channel, LinkedIn included | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/video/mara-faq-spanish-vertical-11s.mp4 |
| `mara-ad-three-doors-vertical-17s.mp4` | Meta paid ad "One Mara, three doors", 17 s, 1080x1920, 5.2 MiB, captions burned in. Public pricing: "Phone answering from $199/month. Lobby kiosk from $449/month." + "Plus one-time setup." | Meta ads: Reels and Stories placements. Never LinkedIn | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/video/mara-ad-three-doors-vertical-17s.mp4 |
| `mara-ad-three-doors-4x5-17s.mp4` | Same ad, 4:5 center crop, 1080x1350, 3.5 MiB | Meta ads: Facebook and Instagram Feed placements. Never LinkedIn | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/video/mara-ad-three-doors-4x5-17s.mp4 |

## mara/site

Assets for mara.themarsnetwork.com. Use the `-ui.jpg` versions on the site; the matching `.png` originals have a blank kiosk screen for any future re-composite. Never crop the AI disclosure out of a UI screenshot when the greeting text is visible.

| File | What it is | Where it is used | Raw URL |
|---|---|---|---|
| `hero-kiosk-lobby.jpg` | Kiosk on a lobby counter with the real greeting screen composited on, 1916x1080 | Hero poster frame behind the video, or the hero image until the video is approved | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/site/hero-kiosk-lobby.jpg |
| `hero-kiosk-visitor.jpg` | Same kiosk with a visitor standing at it, real greeting on screen, 1920x940 | Alternate hero, "Why a face" section | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/site/hero-kiosk-visitor.jpg |
| `hero-vertical-ui.jpg` | Vertical kiosk still with the real greeting screen, 1536x2720 | Mobile hero (9:16), story posts | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/site/hero-vertical-ui.jpg |
| `hero-vertical.png` | Vertical kiosk still, blank screen, 1536x2720 | Re-composite source only | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/site/hero-vertical.png |
| `lobby-wide.png` | Wide lobby from the entrance, kiosk on the far counter, 2720x1536 | Section background, "Built for businesses where the owner is never at the desk" | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/site/lobby-wide.png |
| `avatar-greeting-1080.png` | Mara mid-greeting, square crop from the kiosk, 1080x1080 | "Meet Mara" tile, about block, social profile | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/site/avatar-greeting-1080.png |
| `avatar-idle-1080.png` | Mara waiting, square crop from the kiosk, 1080x1080 | "Meet Mara" tile, about block, social profile | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/site/avatar-idle-1080.png |
| `avatar-popout.png` | Mara on a navy disc with red ring, transparent background, 577x665 | Anywhere she sits on navy | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/site/avatar-popout.png |
| `avatar-cutout.png` | Mara full cutout, transparent background, 1080x1080 | Anywhere she sits on navy | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/site/avatar-cutout.png |
| `ui-greeting.png` | Full kiosk greeting screen, 1920x1080 | "What Mara does" tile: greets | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/site/ui-greeting.png |
| `ui-checkin-all-set.png` | Full kiosk check-in confirmation screen, 1920x1080 | "What Mara does" tile: checks in | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/site/ui-checkin-all-set.png |
| `ui-booking-confirmed.png` | Full kiosk booking confirmation screen, 1920x1080 | "What Mara does" tile: books | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/site/ui-booking-confirmed.png |
| `ui-handoff.png` | Full kiosk human handoff screen, 1920x1080 | "What Mara does" tile: honest by design | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/site/ui-handoff.png |
| `sms-checkin.png` | Real staff text message for a check-in, raw, 1078x339 | "Pings your team" tile | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/site/sms-checkin.png |
| `sms-booking.png` | Real staff text message for a booking, raw, 1080x352 | "Pings your team" tile | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/site/sms-booking.png |
| `tile-sms-booking-1080.png` | Booking text message framed on navy, 1080x1080 | "Pings your team" tile, social | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/site/tile-sms-booking-1080.png |
| `calendar-event.png` | Real Zoho Calendar event, raw, 1080x1622 | "Books appointments" tile | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/site/calendar-event.png |
| `tile-calendar-1080.png` | Zoho Calendar event framed on navy, 1080x1080 | "Books appointments" tile, social | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/site/tile-calendar-1080.png |
| `dental-office-ui.jpg` | Dental front desk with the real greeting screen composited on, 2720x1536 | Industry section: Dental and chiropractic | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/site/dental-office-ui.jpg |
| `dental-office.png` | Dental front desk, blank screen, 2720x1536 | Re-composite source only | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/site/dental-office.png |
| `salon-front-desk-ui.jpg` | Salon front desk with the real greeting screen composited on, 2720x1536 | Industry section: Salons, spas and med-spas | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/site/salon-front-desk-ui.jpg |
| `salon-front-desk.png` | Salon front desk, blank screen, 2720x1536 | Re-composite source only | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/site/salon-front-desk.png |
| `contractor-office-ui.jpg` | Contractor office with the real greeting screen composited on, 2720x1536 | Industry section: Contractors and trades | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/site/contractor-office-ui.jpg |
| `contractor-office.png` | Contractor office, blank screen, 2720x1536 | Re-composite source only | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/site/contractor-office.png |
| `law-office-ui.jpg` | Law office reception with the real greeting screen composited on, 2720x1536 | Industry section: Law, accounting and real estate | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/site/law-office-ui.jpg |
| `law-office.png` | Law office reception, blank screen, 2720x1536 | Re-composite source only | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/site/law-office.png |
| `contractor-jobsite.png` | AI plate, contractor on a job site, no UI, 2720x1536 | Industry section, "the problem" section | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/site/contractor-jobsite.png |
| `salon-owner-phone.png` | AI plate, salon owner on the phone, no UI, 2720x1536 | Industry section, "the problem" section | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/site/salon-owner-phone.png |
| `empty-front-desk.png` | AI plate, empty front desk, no UI, 2720x1536 | "The problem" section | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/site/empty-front-desk.png |
| `mara-wordmark-accent-nolockup.svg` | Mara wordmark, navy letters with accent smile, no lockup line | Nav header on light backgrounds | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/site/mara-wordmark-accent-nolockup.svg |
| `mara-wordmark-accent-on-navy-nolockup.svg` | Mara wordmark, white letters with accent smile, no lockup line | Nav header on navy | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/site/mara-wordmark-accent-on-navy-nolockup.svg |
| `mara-wordmark-accent-on-navy.svg` | Mara wordmark on navy with the "by Mars Network Services" line | Footer, end cards | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/site/mara-wordmark-accent-on-navy.svg |
| `favicon.svg` | Smile-and-eyes on navy, 64 px | Favicon | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/site/favicon.svg |

## mara/wordmark

"mara" lowercase in Outfit Bold, outlined, with a single smile arc under the two a's. Colors: navy #1B2B4A, white, and the accent #E8452B on the smile only. Never color the letters red. PNGs are 2400 px wide with transparent backgrounds. Minimum size 25 mm for the badge file, 40 mm with the lockup line. Clear space at least the height of the m on all sides.

| File | What it is | Where it is used | Raw URL |
|---|---|---|---|
| `mara-badge-navy.svg` | Single-color navy badge mark, no lockup, no accent | Kiosk badge plate, 25 mm, engraving, embroidery | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/wordmark/mara-badge-navy.svg |
| `mara-badge-navy.png` | PNG of mara-badge-navy.svg | Same as the SVG where SVG is not accepted | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/wordmark/mara-badge-navy.png |
| `mara-badge-white.svg` | Single-color white badge mark, no lockup, no accent | Kiosk badge plate on a dark plate | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/wordmark/mara-badge-white.svg |
| `mara-badge-white.png` | PNG of mara-badge-white.svg | Same as the SVG where SVG is not accepted | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/wordmark/mara-badge-white.png |
| `mara-wordmark-navy.svg` | One-color navy wordmark with lockup line | Print, letterhead, anything one-color | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/wordmark/mara-wordmark-navy.svg |
| `mara-wordmark-navy.png` | PNG of mara-wordmark-navy.svg | Same as the SVG where SVG is not accepted | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/wordmark/mara-wordmark-navy.png |
| `mara-wordmark-navy-nolockup.svg` | One-color navy wordmark, no lockup line | One-color print where the MNS line is elsewhere | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/wordmark/mara-wordmark-navy-nolockup.svg |
| `mara-wordmark-navy-nolockup.png` | PNG of mara-wordmark-navy-nolockup.svg | Same as the SVG where SVG is not accepted | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/wordmark/mara-wordmark-navy-nolockup.png |
| `mara-wordmark-accent.svg` | Navy wordmark, accent smile, with lockup line | Site header, end cards, social on light backgrounds | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/wordmark/mara-wordmark-accent.svg |
| `mara-wordmark-accent.png` | PNG of mara-wordmark-accent.svg | Canva, Buffer, email on light backgrounds | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/wordmark/mara-wordmark-accent.png |
| `mara-wordmark-accent-nolockup.svg` | Navy wordmark, accent smile, no lockup line | Light backgrounds where the MNS line is elsewhere | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/wordmark/mara-wordmark-accent-nolockup.svg |
| `mara-wordmark-accent-nolockup.png` | PNG of mara-wordmark-accent-nolockup.svg | Canva, Buffer, email on light backgrounds | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/wordmark/mara-wordmark-accent-nolockup.png |
| `mara-wordmark-accent-on-navy.svg` | White wordmark, accent smile, with lockup line | Site header, end cards, social on navy | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/wordmark/mara-wordmark-accent-on-navy.svg |
| `mara-wordmark-accent-on-navy.png` | PNG of mara-wordmark-accent-on-navy.svg | Canva, Buffer, email on navy | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/wordmark/mara-wordmark-accent-on-navy.png |
| `mara-wordmark-accent-on-navy-nolockup.svg` | White wordmark, accent smile, no lockup line | Flyer and social headline, navy backgrounds | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/wordmark/mara-wordmark-accent-on-navy-nolockup.svg |
| `mara-wordmark-accent-on-navy-nolockup.png` | PNG of mara-wordmark-accent-on-navy-nolockup.svg | Canva, Buffer, email on navy | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/wordmark/mara-wordmark-accent-on-navy-nolockup.png |
| `mara-wordmark-white.svg` | One-color white wordmark with lockup line | Reversed, one color | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/wordmark/mara-wordmark-white.svg |
| `mara-wordmark-white.png` | PNG of mara-wordmark-white.svg | Same as the SVG where SVG is not accepted | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/wordmark/mara-wordmark-white.png |
| `mara-wordmark-white-nolockup.svg` | One-color white wordmark, no lockup line | Reversed, one color, MNS line elsewhere | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/wordmark/mara-wordmark-white-nolockup.svg |
| `mara-wordmark-white-nolockup.png` | PNG of mara-wordmark-white-nolockup.svg | Same as the SVG where SVG is not accepted | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/wordmark/mara-wordmark-white-nolockup.png |

## mara/flyers

Print and social graphics built with the Mara wordmark, MNS colors and Outfit. No prices on any flyer.

| File | What it is | Where it is used | Raw URL |
|---|---|---|---|
| `mara-flyer-letter.pdf` | US Letter handout. SUPERSEDED 2026-10-07: shows the retired (813) 501-5467 number | Nothing new; use mara-flyer-letter-v2.pdf | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/flyers/mara-flyer-letter.pdf |
| `mara-flyer-letter-v2.pdf` | US Letter print-ready handout, QR to mara.themarsnetwork.com, main number (386) 359-4179 | Leave-behind for builder offices, salons, dental and professional offices | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/flyers/mara-flyer-letter-v2.pdf |
| `mara-same-brain-square-1080.png` | "One receptionist. Every door." square, 1080x1080, front desk / phone / website chat feeding one Mara, no CTA or pricing | Facebook group posts, Buffer | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/flyers/mara-same-brain-square-1080.png |
| `mara-social-square-1080.png` | Square social graphic, 1080x1080 | Instagram and Facebook feed posts, Meta static ads | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/flyers/mara-social-square-1080.png |
| `mara-avatar-popout.png` | Mara on a navy disc with red ring, transparent background, 577x665 | Flyer and social graphics | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/flyers/mara-avatar-popout.png |
| `mara-avatar-cutout.png` | Mara full cutout, transparent background, 1080x1080 | Anywhere she sits on navy | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mara/flyers/mara-avatar-cutout.png |

## mns/social

Instagram-ready stills for MNS (not Mara) posts. JPEG. The Design Center file is a real screenshot; the other three are AI-generated (Kling image v3 omni / Gemini 3 Pro Image via the Kling MCP, 2026-09-21), used as portfolio imagery by Alex's decision on 2026-09-21.

| File | What it is | Where it is used | Raw URL |
|---|---|---|---|
| `design-center-floorplan-2026-09.jpg` | Real UniFi Design Center screenshot, camera and AP layout on a commercial floor plan, tenant names blurred, 1080x1035 | Instagram 9/22 "Every camera project starts here" | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/social/design-center-floorplan-2026-09.jpg |
| `switch-stack-rack-2026-09.jpg` | Wall-mount rack: patch panel, dressed blue Cat6 into a 24-port switch, router shelf, UPS | Instagram 9/26 "A rack you can read" | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/social/switch-stack-rack-2026-09.jpg |
| `closet-before-2026-09.jpg` | Wiring closet before cleanup, tangled cables, router on its side | Instagram 9/30 before/after carousel, frame 1 | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/social/closet-before-2026-09.jpg |
| `closet-after-2026-09.jpg` | Same closet after cleanup, dressed enclosure, clear floor | Instagram 9/30 before/after carousel, frame 2 | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/social/closet-after-2026-09.jpg |

## mns/logo

Mars Network Services logo set. Flat navy and red-orange is primary. Icon versions only in circular crops; the lockup never goes in an avatar. Do not recolor, stretch or add effects. Gradient versions are a legacy option for Instagram only, never B2B.

| File | What it is | Where it is used | Raw URL |
|---|---|---|---|
| `mns-lockup-flat.svg` | Primary logo: navy M, red roof, company name | Website header, documents, proposals, cover images | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/logo/mns-lockup-flat.svg |
| `mns-lockup-flat.png` | PNG of the primary lockup, 2400x800 | Canva, Buffer, email signatures | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/logo/mns-lockup-flat.png |
| `mns-lockup-white.svg` | White lockup for dark backgrounds | Navy sections, dark cover images | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/logo/mns-lockup-white.svg |
| `mns-lockup-white.png` | PNG of the white lockup, 2400x800, transparent | Canva, Buffer, email on navy | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/logo/mns-lockup-white.png |
| `mns-lockup-gradient.svg` | Legacy gradient lockup | Instagram only, if at all | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/logo/mns-lockup-gradient.svg |
| `mns-lockup-gradient.png` | PNG of the gradient lockup, 2400x800 | Instagram only, if at all | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/logo/mns-lockup-gradient.png |
| `mns-icon-flat.svg` | Primary icon, flat navy and red-orange | Square and circular avatars, favicons, anywhere the name would be unreadable | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/logo/mns-icon-flat.svg |
| `mns-icon-flat-1024.png` | PNG of the flat icon, 1024x1024 | Social avatars, app icons | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/logo/mns-icon-flat-1024.png |
| `mns-icon-white.svg` | White icon for dark backgrounds | Kiosk badge plate, site footer on navy | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/logo/mns-icon-white.svg |
| `mns-icon-white-1024.png` | PNG of the white icon, 1024x1024, transparent | Canva, Buffer on navy | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/logo/mns-icon-white-1024.png |
| `mns-icon-navy.svg` | One-color navy icon | Invoices, stamps, embroidery | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/logo/mns-icon-navy.svg |
| `mns-icon-navy-1024.png` | PNG of the navy icon, 1024x1024, transparent | One-color contexts where SVG is not accepted | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/logo/mns-icon-navy-1024.png |
| `mns-icon-gradient.svg` | Legacy gradient icon | Instagram only, if at all | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/logo/mns-icon-gradient.svg |
| `mns-icon-gradient-1024.png` | PNG of the gradient icon, 1024x1024 | Instagram only, if at all | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/logo/mns-icon-gradient-1024.png |
| `mns-facebook-cover.png` | Facebook page cover, 1640x624 | Facebook page header | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/logo/mns-facebook-cover.png |
| `mns-linkedin-banner.png` | LinkedIn company page banner, 4200x700 | LinkedIn company page header | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/logo/mns-linkedin-banner.png |

## mns/fonts

Outfit is the brand typeface. Serve these from media.themarsnetwork.com with `@font-face` or upload them to the Canva Brand Kit.

| File | What it is | Where it is used | Raw URL |
|---|---|---|---|
| `Outfit-Bold.ttf` | Outfit Bold, TrueType | Headlines, wordmarks, site headings, Canva Brand Kit | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/fonts/Outfit-Bold.ttf |
| `Outfit-Regular.ttf` | Outfit Regular, TrueType | Body copy, site text, Canva Brand Kit | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/fonts/Outfit-Regular.ttf |

## mns/social/2026-12
MNS feed cards for Facebook and Instagram (and two LinkedIn posts), Dec 6 to 12, 2026 (1080x1350 at 2x). Scheduled in Metricool on the MNS brand. The two `orbitmate` cards are on hold (posts pulled to drafts Dec 6). Generator: MNS Marketing\design\social-cards-2026-12\.

| File | Raw URL |
|---|---|
| `mns-2026-12-06-holiday-network-checks.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/social/2026-12/mns-2026-12-06-holiday-network-checks.png |
| `mns-2026-12-06-label-both-ends.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/social/2026-12/mns-2026-12-06-label-both-ends.png |
| `mns-2026-12-06-whole-home-audio.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/social/2026-12/mns-2026-12-06-whole-home-audio.png |
| `mns-2026-12-07-delivery-texts.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/social/2026-12/mns-2026-12-07-delivery-texts.png |
| `mns-2026-12-07-mara-hq.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/social/2026-12/mns-2026-12-07-mara-hq.png |
| `mns-2026-12-07-mara.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/social/2026-12/mns-2026-12-07-mara.png |
| `mns-2026-12-07-orbitmate.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/social/2026-12/mns-2026-12-07-orbitmate.png |
| `mns-2026-12-07-release-channels.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/social/2026-12/mns-2026-12-07-release-channels.png |
| `mns-2026-12-08-m365-cleanup.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/social/2026-12/mns-2026-12-08-m365-cleanup.png |
| `mns-2026-12-08-managed-it.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/social/2026-12/mns-2026-12-08-managed-it.png |
| `mns-2026-12-08-website-basics.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/social/2026-12/mns-2026-12-08-website-basics.png |
| `mns-2026-12-08-wifi-dead-zones.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/social/2026-12/mns-2026-12-08-wifi-dead-zones.png |
| `mns-2026-12-09-backups.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/social/2026-12/mns-2026-12-09-backups.png |
| `mns-2026-12-09-morning-page.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/social/2026-12/mns-2026-12-09-morning-page.png |
| `mns-2026-12-09-prewire.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/social/2026-12/mns-2026-12-09-prewire.png |
| `mns-2026-12-09-protect-alarm.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/social/2026-12/mns-2026-12-09-protect-alarm.png |
| `mns-2026-12-10-orbitmate-handles.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/social/2026-12/mns-2026-12-10-orbitmate-handles.png |
| `mns-2026-12-10-outdoor-lighting.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/social/2026-12/mns-2026-12-10-outdoor-lighting.png |
| `mns-2026-12-10-winter-break.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/social/2026-12/mns-2026-12-10-winter-break.png |
| `mns-2026-12-11-listings-match.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/social/2026-12/mns-2026-12-11-listings-match.png |
| `mns-2026-12-11-local-smart-home.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/social/2026-12/mns-2026-12-11-local-smart-home.png |
| `mns-2026-12-11-network-down.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/social/2026-12/mns-2026-12-11-network-down.png |
| `mns-2026-12-11-password-manager.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/social/2026-12/mns-2026-12-11-password-manager.png |
| `mns-2026-12-11-website-assistant.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/social/2026-12/mns-2026-12-11-website-assistant.png |
| `mns-2026-12-12-camera-check.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/social/2026-12/mns-2026-12-12-camera-check.png |
| `mns-2026-12-12-unifi-backups.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/social/2026-12/mns-2026-12-12-unifi-backups.png |
| `mns-2026-12-12-who-we-are.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/social/2026-12/mns-2026-12-12-who-we-are.png |
| `mns-2026-12-14-wifi-in-the-walls.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/social/2026-12/mns-2026-12-14-wifi-in-the-walls.png |
| `mara-2026-12-16-calls-fly-away.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/social/2026-12/mara-2026-12-16-calls-fly-away.png |
| `mns-2026-12-13-doorbell-placement.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/social/2026-12/mns-2026-12-13-doorbell-placement.png |
| `mns-2026-12-13-new-devices.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/social/2026-12/mns-2026-12-13-new-devices.png |
| `mns-2026-12-13-smart-tv-settings.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/social/2026-12/mns-2026-12-13-smart-tv-settings.png |
| `mns-2026-12-14-gift-card-scam.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/social/2026-12/mns-2026-12-14-gift-card-scam.png |
| `mns-2026-12-14-guest-wifi.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/social/2026-12/mns-2026-12-14-guest-wifi.png |
| `mns-2026-12-14-mara-hq.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/social/2026-12/mns-2026-12-14-mara-hq.png |
| `mns-2026-12-14-old-laptops.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/social/2026-12/mns-2026-12-14-old-laptops.png |
| `mns-2026-12-15-chromebook-carts.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/social/2026-12/mns-2026-12-15-chromebook-carts.png |
| `mns-2026-12-15-conduit.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/social/2026-12/mns-2026-12-15-conduit.png |
| `mns-2026-12-15-contact-form.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/social/2026-12/mns-2026-12-15-contact-form.png |
| `mns-2026-12-15-new-hire-laptop.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/social/2026-12/mns-2026-12-15-new-hire-laptop.png |
| `mns-2026-12-16-mobile-speed.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/social/2026-12/mns-2026-12-16-mobile-speed.png |
| `mns-2026-12-16-outdoor-wifi.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/social/2026-12/mns-2026-12-16-outdoor-wifi.png |
| `mns-2026-12-16-poe-budget.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/social/2026-12/mns-2026-12-16-poe-budget.png |
| `mns-2026-12-16-w2-scam.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/social/2026-12/mns-2026-12-16-w2-scam.png |
| `mns-2026-12-17-erate-timing.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/social/2026-12/mns-2026-12-17-erate-timing.png |
| `mns-2026-12-17-guest-lighting.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/social/2026-12/mns-2026-12-17-guest-lighting.png |
| `mns-2026-12-17-home-theater.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/social/2026-12/mns-2026-12-17-home-theater.png |
| `mns-2026-12-17-mara-after-hours.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/social/2026-12/mns-2026-12-17-mara-after-hours.png |
| `mns-2026-12-17-mfa-prompts.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/social/2026-12/mns-2026-12-17-mfa-prompts.png |
| `mns-2026-12-18-certificate.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/social/2026-12/mns-2026-12-18-certificate.png |
| `mns-2026-12-18-kids-bedtime-wifi.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/social/2026-12/mns-2026-12-18-kids-bedtime-wifi.png |
| `mns-2026-12-18-mara-holiday-hours.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/social/2026-12/mns-2026-12-18-mara-holiday-hours.png |
| `mns-2026-12-18-one-wifi-name.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/social/2026-12/mns-2026-12-18-one-wifi-name.png |
| `mns-2026-12-18-out-of-office.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/social/2026-12/mns-2026-12-18-out-of-office.png |
| `mns-2026-12-19-guest-qr.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/social/2026-12/mns-2026-12-19-guest-qr.png |
| `mns-2026-12-19-network-closet.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/social/2026-12/mns-2026-12-19-network-closet.png |
| `mns-2026-12-19-passkeys.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/mns/social/2026-12/mns-2026-12-19-passkeys.png |

## sunshine-elf-post/social/2026-12
Sunshine Elf Post feed images, stories, carousel, reel and Pinterest pins for Dec 6 to 12, 2026. `elf-kit-*` are copies of the December kit in MNS Marketing\sunshine-elf-post-2026-12; `elf-2026-12-*` are new 4:5 graphics; `pin-2026-12-*` are 2:3 Pinterest pins with no dates on the image. Scheduled in Metricool on the Sunshine Elf Post brand (Facebook, Instagram, TikTok, Pinterest).

| File | Raw URL |
|---|---|
| `elf-2026-12-09-brothers-and-sisters.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/sunshine-elf-post/social/2026-12/elf-2026-12-09-brothers-and-sisters.png |
| `elf-2026-12-10-pet-note.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/sunshine-elf-post/social/2026-12/elf-2026-12-10-pet-note.png |
| `elf-2026-12-12-last-weekend.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/sunshine-elf-post/social/2026-12/elf-2026-12-12-last-weekend.png |
| `elf-2026-12-15-dear-santa.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/sunshine-elf-post/social/2026-12/elf-2026-12-15-dear-santa.png |
| `elf-2026-12-16-printable-steps.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/sunshine-elf-post/social/2026-12/elf-2026-12-16-printable-steps.png |
| `elf-2026-12-18-elf-route.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/sunshine-elf-post/social/2026-12/elf-2026-12-18-elf-route.png |
| `elf-kit-10-story-last-call-dec-14.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/sunshine-elf-post/social/2026-12/elf-kit-10-story-last-call-dec-14.png |
| `elf-kit-13-after-dec14-printable.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/sunshine-elf-post/social/2026-12/elf-kit-13-after-dec14-printable.png |
| `elf-kit-14-after-dec14-porch-dropoff.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/sunshine-elf-post/social/2026-12/elf-kit-14-after-dec14-porch-dropoff.png |
| `elf-kit-17-story-countdown-tomorrow-post-dec-13.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/sunshine-elf-post/social/2026-12/elf-kit-17-story-countdown-tomorrow-post-dec-13.png |
| `elf-kit-18-story-countdown-tonight-post-dec-14.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/sunshine-elf-post/social/2026-12/elf-kit-18-story-countdown-tonight-post-dec-14.png |
| `elf-kit-19-story-after-dec14-still-has-you.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/sunshine-elf-post/social/2026-12/elf-kit-19-story-after-dec14-still-has-you.png |
| `pin-2026-12-dear-santa.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/sunshine-elf-post/social/2026-12/pin-2026-12-dear-santa.png |
| `pin-2026-12-printable-letter.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/sunshine-elf-post/social/2026-12/pin-2026-12-printable-letter.png |
| `pin-2026-12-print-at-grandmas.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/sunshine-elf-post/social/2026-12/pin-2026-12-print-at-grandmas.png |
| `pin-2026-12-elf-reads-every-letter.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/sunshine-elf-post/social/2026-12/pin-2026-12-elf-reads-every-letter.png |
| `pin-2026-12-santa-en-espanol.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/sunshine-elf-post/social/2026-12/pin-2026-12-santa-en-espanol.png |
| `pin-2026-12-what-to-tell-the-elves.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/sunshine-elf-post/social/2026-12/pin-2026-12-what-to-tell-the-elves.png |
| `elf-tt-2026-12-14-1.jpg` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/sunshine-elf-post/social/2026-12/tiktok/photos/elf-tt-2026-12-14-1.jpg |
| `elf-tt-2026-12-14-2.jpg` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/sunshine-elf-post/social/2026-12/tiktok/photos/elf-tt-2026-12-14-2.jpg |
| `elf-tt-2026-12-15-1.jpg` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/sunshine-elf-post/social/2026-12/tiktok/photos/elf-tt-2026-12-15-1.jpg |
| `elf-tt-2026-12-15-2.jpg` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/sunshine-elf-post/social/2026-12/tiktok/photos/elf-tt-2026-12-15-2.jpg |
| `elf-tt-2026-12-16-1.jpg` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/sunshine-elf-post/social/2026-12/tiktok/photos/elf-tt-2026-12-16-1.jpg |
| `elf-tt-2026-12-17-1.jpg` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/sunshine-elf-post/social/2026-12/tiktok/photos/elf-tt-2026-12-17-1.jpg |
| `elf-tt-2026-12-18-1.jpg` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/sunshine-elf-post/social/2026-12/tiktok/photos/elf-tt-2026-12-18-1.jpg |
| `elf-tt-2026-12-19-1.jpg` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/sunshine-elf-post/social/2026-12/tiktok/photos/elf-tt-2026-12-19-1.jpg |
| `elf-kit-01-feed-santa-knows-their-town.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/sunshine-elf-post/social/2026-12/elf-kit-01-feed-santa-knows-their-town.png |
| `elf-kit-02-feed-biscuit-pinecone.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/sunshine-elf-post/social/2026-12/elf-kit-02-feed-biscuit-pinecone.png |
| `elf-kit-03-feed-es-carta-en-espanol.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/sunshine-elf-post/social/2026-12/elf-kit-03-feed-es-carta-en-espanol.png |
| `elf-kit-04-feed-no-snow-still-magic.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/sunshine-elf-post/social/2026-12/elf-kit-04-feed-no-snow-still-magic.png |
| `elf-kit-05-feed-grandparents.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/sunshine-elf-post/social/2026-12/elf-kit-05-feed-grandparents.png |
| `elf-kit-06-feed-two-homes.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/sunshine-elf-post/social/2026-12/elf-kit-06-feed-two-homes.png |
| `elf-kit-07-feed-pick-your-letter.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/sunshine-elf-post/social/2026-12/elf-kit-07-feed-pick-your-letter.png |
| `elf-kit-08-feed-real-pen-real-ink.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/sunshine-elf-post/social/2026-12/elf-kit-08-feed-real-pen-real-ink.png |
| `elf-kit-09-feed-es-santa-escribe-en-espanol.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/sunshine-elf-post/social/2026-12/elf-kit-09-feed-es-santa-escribe-en-espanol.png |
| `elf-kit-12-carousel-1-cover.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/sunshine-elf-post/social/2026-12/elf-kit-12-carousel-1-cover.png |
| `elf-kit-12-carousel-2-tell-us.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/sunshine-elf-post/social/2026-12/elf-kit-12-carousel-2-tell-us.png |
| `elf-kit-12-carousel-3-santa-writes-elf-checks.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/sunshine-elf-post/social/2026-12/elf-kit-12-carousel-3-santa-writes-elf-checks.png |
| `elf-kit-12-carousel-4-real-ink-real-stamp.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/sunshine-elf-post/social/2026-12/elf-kit-12-carousel-4-real-ink-real-stamp.png |
| `elf-kit-12-carousel-5-order-by-dec-14.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/sunshine-elf-post/social/2026-12/elf-kit-12-carousel-5-order-by-dec-14.png |
| `elf-kit-15-story-countdown-5-days-post-dec-09.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/sunshine-elf-post/social/2026-12/elf-kit-15-story-countdown-5-days-post-dec-09.png |
| `elf-kit-16-story-countdown-3-days-post-dec-11.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/sunshine-elf-post/social/2026-12/elf-kit-16-story-countdown-3-days-post-dec-11.png |
| `elf-kit-22-reel-letter-writes-itself.mp4` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/sunshine-elf-post/social/2026-12/elf-kit-22-reel-letter-writes-itself.mp4 |
| `pin-2026-12-brothers-and-sisters.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/sunshine-elf-post/social/2026-12/pin-2026-12-brothers-and-sisters.png |
| `pin-2026-12-pet-note.png` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/sunshine-elf-post/social/2026-12/pin-2026-12-pet-note.png |
| `tiktok` | https://raw.githubusercontent.com/marsnetwork90/mns-media/main/sunshine-elf-post/social/2026-12/tiktok |

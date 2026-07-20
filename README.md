# PROMKLOD Website — Updated Structure

## Main pages
- `index.html` — Home and interactive hero
- `about-us.html` — Concise About page
- `packages.html` — Package comparison
- `baby-nest.html`, `baby-bloom.html`, `baby-dream.html`, `baby-choice.html` — Package detail pages
- `room-essentials.html` — Details for the 8 Hero Banner elements with direct anchor links
- `contact.html` — Consultation form that opens the visitor’s email app
- `faq.html` — Frequently asked questions
- `privacy-policy.html` — Privacy information
- `404.html` — Not-found page

## Internal links
All website pages are stored at the same root level. Internal links therefore point directly to the actual `.html` files, such as `packages.html`, `contact.html`, and `baby-nest.html`. Shared assets remain inside `assets/`, while shared scripts remain inside `components/`.

## Hero popup items
The home-page hero contains 8 responsive hotspots: crib, changing table, nursing chair, storage, décor, skincare, daily essentials and diaper care. Each hotspot links to the matching anchor inside `room-essentials.html`. Hotspot positions are calculated against the actual `object-cover` crop, so they stay attached to the room image across desktop sizes. On mobile, visible points can be tapped.

## Images
Large PNG files were converted to semantic WebP assets to improve loading speed while keeping the original visual style.

## Contact form
No server endpoint was supplied. The form therefore opens `mailto:hello@promklod.com` transparently and does not pretend to save or submit data to a database. Replace the email address in `index.html`, `contact.html`, `components/footer.js`, and `privacy-policy.html` if needed.

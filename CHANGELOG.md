# Changelog

## 1.7.4
- Fixed "Google sign-in did not finish. Allow pop-ups and try again." The Google window is now opened straight from your tap (Google's script is loaded in advance), so browsers no longer treat it as a blocked pop-up. If the first tap lands before the script has loaded, the page says so and asks for one more tap.
- Sign-in errors are now specific: blocked pop-up, cancelled, access denied (for apps still in Testing), or an unknown Google error with its code.

## 1.7.3
- Added a privacy policy page at /privacy (needed by Google to publish the sign-in to everyone) and a footer link to it.

## 1.7.2
- Google client ID added, so "Sign in with Google" is switched on.

## 1.7.1
- Photos: each trip card now has a wide photo banner across the top instead of a photo stretched down a tall side column, so pictures are no longer zoomed or distorted. The price summary sits on the banner, and the leftover pink/orange/violet fallback colours were replaced with the green theme.
- The "Sign in with Google" button is now always visible. Until a Google client ID is added it explains that sign-in is not switched on yet (see SYNC_SETUP.md).

## 1.7.0
- Optional "Sign in with Google": your preferences, saved trips, packing ticks, split-cost data and Budget planner destination sync across devices. The data lives in one small file in a hidden app folder in your own Google Drive (drive.appdata scope). There is no Wanderly server or database. Sign out and "Delete synced copy" are in the account panel. The button stays hidden until a Google client ID is added; see SYNC_SETUP.md.
- Trip cards now say plainly when your dates give more nights than a place needs ("You have 4 nights here, but most people are happy with 2 to 4"), show roughly how much cutting them saves, and have a one-tap "Make it 2 nights" button. They also warn when a place needs more nights than you have, and when the journey is so long that a very short trip is mostly travelling.

## 1.6.0
- New "Budget planner" tab: search any place in India, and with your dates, nights and group it prices the whole trip in three styles (Lean, Comfortable, Premium): getting there, stay, food, local transport, activities and a buffer. It also shows commute options with live-booking buttons, where to stay, a simple timeline, season and altitude notes, and a packing list. It never suggests places.
- Real photos for the searched place: a hero photo plus a small gallery from Wikipedia and Wikimedia Commons, each linking to its source and licence.
- Destination photos on the "Plan a trip" cards now use standard Wikimedia sizes so they load reliably (photo cache bumped to v2).

## 1.5.0
- Result cards: the colored strip is now a photo of the destination with a frosted-glass tab holding match %, price, travel, stay and journey time. Photos come from Wikipedia (loaded in the browser, cached, with the old gradient as fallback).

## 1.4.0
- "Starting from" is now a type-to-search box covering any city or town in India (nearest airport picked automatically).
- Brighter look: sunrise hero, colourful quick-start tiles, emoji vibe chips, gradient buttons and ticket stubs.

## 1.3.0
- Glass look: soft green aurora backdrop, frosted cards and header.
- New hero: "Where will you go next?"
- Quick-start tiles: snow trip, long break under Rs 8,000, beach escape for two, solo women friendly.

## 1.2.0
- New look: forest green and lime, cream surfaces, pill-shaped controls, large rounded cards.
- Destination cards use a lime ticket stub with the match score.
- Friendlier type (Outfit + Figtree), sentence-case labels, softer calendar.
- Dark mode retuned to deep green.

## 1.1.0
- Service worker: installable to the home screen and works offline.
- Maskable icon and `id`/`scope` added to the web manifest.
- Vercel Web Analytics script added (active once enabled in the dashboard).
- Version label in the footer.

## 1.0.0
- First release.

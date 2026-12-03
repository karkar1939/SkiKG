# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack

Static browser site: HTML, CSS, JavaScript, and a JSON catalog, deployable on any static host. Supabase Auth is an optional identity provider for email, Google, and Apple sign-in. The static version has no booking API, payment processing, or application server.

## Users

- **Guest** — wants to know about skiing in Kyrgyzstan; browses resorts, skipass prices, hotels.
- **Tourist** — compares published prices and nearby stays. The browser-only site can prepare request drafts but cannot confirm bookings.
- **Staff** — sees who booked skipass or hotel at their place.
- **Admin** — maintains resorts, tariffs, hotels, rooms, orders.

## Product Purpose

SkiKG is one website for all ski bases in Kyrgyzstan. Guests learn, register, buy a skipass (cable car only), or book official and nearby hotels. Success: a visitor can compare real bases, place a skipass or hotel order, and staff can see that order.

## Positioning

One catalog of real Kyrgyz ski bases with last published public lift prices (season labelled), skipass and hotel sold separately, three languages (ky, ru, en). Neighbouring resort sites only sell their own mountain.

## Operating Context

Winter trip planning from Bishkek or Karakol. Prices in KGS. The static catalog reads from `static/data/catalog.json`. Bookings, payments, staff operations, and email receipts require a future backend. Supabase Auth needs the project's public URL and anon key in `static/js/config.js` and enabled Google and Apple providers.

## Capabilities and Constraints

- Skipass = cable-car / chairlift access only; not rental, meals, or lodging.
- Skipass and hotel are independent.
- The static version does not persist hotel or skipass orders.
- No live bank API in v1.
- Weather, maps, ski school, rental, transfer, reviews: later (admin-added).
- UI in Kyrgyz, Russian, English.
- Real resort names and last published prices; 2026/27 missing for Karakol and Chunkurchak — label the season.

## Brand Commitments

- Name: **SkiKG**.
- Visual pin (user, 3 Dec 2026): “use smooth shapes; use color in range cian and white. font: oxanium”.
- Voice: plain, factual, Kyrgyz ski bases by real names. Standard UI copy for standard actions (Register, Log in, Book, Buy skipass).

## Evidence on Hand

- SRS.md in this repo (interview + sources, Dec 2026).
- Official / last published: karakol-ski.kg, chunkurchak.kg, kashka-suu.kg; overviews Visit Alatoo, Meiman.
- No licensed photography in-repo; do not invent testimonials or unpublished 2026/27 tariffs.

## Product Principles

1. One mountain at a time: sell the cable car or the room, never force a bundle.
2. Publish the price with the season it came from.
3. Confirmed bookings and staff tools require a future backend.
4. Languages are first-class, not an afterthought.

## Accessibility & Inclusion

Three languages (ky, ru, en). Contrast must hold on cyan-on-white. Child skipass ages follow published resort rules (typically under 12).

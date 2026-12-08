# Marriott Savannah Riverfront · Guest App

An interactive guest-experience prototype for a **real** property — Marriott
Savannah Riverfront (100 General McIntosh Blvd, Savannah, GA). Single
self-contained HTML file, no build step. Independent prototype, not the
official Marriott app.

## The journey it prototypes

- **Stay** — photo hero with **live Savannah weather** (Open-Meteo), reservation with real rates, digital key (tap to unlock), live order & request status
- **Explore** — four real room types (2 Queen $182 · King $224 · River View $259, real Dec 2026 rates from marriott.com & aggregators), photo cards, an Executive Suite quote card, and a **real interactive map** (OpenStreetMap) of the property and River Street / City Market / Forsyth Park
- **Order** — in-room dining (Blue Savannah Bistro / Atrium Bar) with cart and a live kitchen tracker
- **Concierge** — chat that actually does things: sends towels, sets late checkout, books Magnolia Spa, quotes suites, answers with live weather, and creates real requests in app state
- **Account** — Bonvoy profile, stays, order history, persisted preferences, demo reset

## Real data & live services

- Room types, sizes, amenities (THANN, Magnolia Spa, Blue Savannah Bistro) from marriott.com; rates from Priceline/Hotels.com (Dec 2026)
- Live weather by Open-Meteo · map tiles © OpenStreetMap · photos via Unsplash
- State persists in `localStorage`. **Account → Reset prototype** clears it.

## Run locally

Open `index.html` in any browser. That's it.

## Design notes

Operate-first composition (actions over browsing) · Fraunces + Hanken Grotesk ·
pine / brass / cream palette · original UI, not a Marriott asset clone.


# House Auction Listing

An interactive map of houses and land plots auctioned through lelang.go.id, the Indonesian state auction portal
(DJKN / KPKNL), for Jakarta, Bekasi, Depok and South Tangerang. It was built to shortlist auction houses that a
cash buyer could realistically bid on, with every known risk written next to each lot.

**Live map:** https://hudiyaresa.github.io/house-auction-listing/

The page itself is in Indonesian, because the source data, addresses and auction rules are Indonesian.

## Table of Contents

1. [What it shows](#what-it-shows)
2. [Filters](#filters)
3. [How the data was built](#how-the-data-was-built)
4. [Estimates and their limits](#estimates-and-their-limits)
5. [Project structure](#project-structure)
6. [Run locally](#run-locally)

## What it shows

- **Auction lots** still open for bidding: houses with a reserve price (nilai limit) up to Rp 2 billion and land
  plots up to Rp 500 million. Houses are circles, land plots are triangles.
- **Priority color**: blue (A) means within 3 km of the Jatiwaringin toll gate, or an estimated 45 minutes or less
  by public transport at rush hour to the Ministry of Forestry office (Manggala Wanabakti, Senayan). Purple (B) is
  slightly outside that, gray (C) is far. A red outline means the lot has at least one high risk.
- **Hover** a lot for a photo, reserve price, estimated cash needed, distances and a risk count.
  **Click** it for all photos, a cash breakdown, an estimated market value, the deposit deadline, the seller,
  the estimated transit route, the full risk list, and links to the lot page, Google Maps and Street View.
- **Risk notes per lot**: occupancy unknown (or the bank booklet's condition code when the lot also appears there),
  flood history of the exact RT for Jakarta addresses, certificate type (SHGB or missing), a tight deposit deadline,
  heavy interest (view count in the top 25%), reserve price too close to or suspiciously far below the market
  estimate, missing building size and room count, and an approximate map position.
- **Layers**: the 3 km toll-gate circle and the Manggala pin, Jakarta flood history per RT (BPBD 2021-24),
  KRL / LRT / MRT stations, TransJakarta BRT stops and toll gates.
- Schools around priority A and B lots: primary (SD, MI), junior high (SMP, MTs) and senior high (SMA, MA), public
  and private. Click a lot and the map draws a 1, 1.5, 2 or 3 km circle around it and marks the schools inside,
  even when the school layer is off. The popup lists the nearest schools per level, the nearest public primary
  school and the nearest ranked school. Checkboxes choose the levels, public schools only, or ranked schools only.
  A ring marks a school ranked in UTBK 2022 or TKA SMP 2026, or one often recommended on Threads. Those rankings
  only cover East Jakarta and western Bekasi, so schools elsewhere have no ring.
- Price per m² of land for Jakarta houses: the reserve price divided by the land size, compared with the median of
  other Jakarta house auctions in the same kecamatan (at least 8 lots), or the same city when there are fewer. The
  history covers every Jakarta house lot seen since 30 October 2026, at any price, with re-auctioned houses counted
  once. The hover, popup and list show how far a lot sits above or below that median, and the dot color can be
  switched to it: dark green for the cheapest quarter, light green below the median, yellow above it, brown for the
  most expensive quarter. A side panel lists the median and mean per city.
- Lots whose deposit deadline has passed are hidden by the page itself, counted from the viewer's date, so the map
  stays clean between data refreshes.
- Works on a phone and follows the system light or dark theme.

## Filters

Category, priority, distance to the toll gate or minutes to Manggala (either one is enough), maximum market value,
reserve price range, an assumed winning bid above the reserve (to recalculate cash), maximum cash, minimum land
size, days left before the deposit deadline, recently added lots, hide flooded RTs, hide high-risk lots, SHM only,
free text and city. The priority filter starts at A + B, the area around the Jatiwaringin toll gate and the lots
with a short commute to Manggala. Lots can also be sorted by the nearest public primary school, the nearest
ranked school, or the cheapest price per m² against nearby auctions, and filtered to lots below that median.
Filters are remembered in the browser. The visible lots can be downloaded as CSV, with the nearest schools and the
price per m² comparison included.

## How the data was built

1. **Catalog**: every open lot in the Rumah and Tanah categories, per city, from the public lelang.go.id API.
   No login is needed to read lots; a verified account is only needed to bid.
2. **Lot details**: address, certificate, land size, seller, photos and view count. Lots whose deposit deadline
   has passed, or that left the catalog, are dropped on every refresh, and new lots are marked "baru".
3. **Location**: the portal gives no coordinates, so each lot is placed at the center of its kelurahan, parsed from
   the address. Jakarta uses the BPBD RT boundaries; other cities use OpenStreetMap Nominatim.
4. **Flood**: for Jakarta, the RT and RW in the address are matched to BPBD flood records for 2021-24. When the RT
   cannot be read, the share of flooded RTs in the kelurahan is shown instead. Outside Jakarta there is no data.
5. **Transit time** to Manggala Wanabakti: walking or a motorbike taxi to the nearest stations, waiting time,
   average rush-hour speeds (KRL 30, MRT 32, LRT 35, BRT 16 km/h), a transfer penalty, then the last leg from
   Palmerah station, Istora MRT or the nearest BRT stop.
6. **Market value**: median land price per m² of rumah123 listings with a similar land size (0.6 to 1.6 times)
   within 1.5 or 2.5 km, times the lot's land size.
7. **Cash needed**: price × 1.03 (2% auction fee plus about 1% other costs) plus 5% BPHTB above the tax-free
   threshold (Rp 250 million in Jakarta, assumed Rp 80 million elsewhere).
8. **Schools**: every SD, SMP and SMA within 3 km of a priority A or B lot, from the Ministry of Education and
   Ministry of Religious Affairs school list published by datawan-labs. Rankings come from the companion
   [school map](https://hudiyaresa.github.io/nearby-school-listings/). Schools whose coordinates the dataset flags
   as uncertain get a dashed outline.
9. **Price per m²**: every Jakarta house lot the scraper has seen is kept in a local cache, including lots above the
   map's price limit, because finished lots disappear from lelang.go.id (their pages return 404). Each lot on the map
   is compared with the median reserve price per m² of the other lots in its kecamatan, then its city, then all of
   Jakarta. Grouping by total price was left out on purpose, since expensive lots sit in expensive areas and the
   comparison would go in circles. Land size classes were tried and dropped, because they showed no consistent effect.

## Estimates and their limits

- Pins are kelurahan centers, so a house can be 1 to 2 km away from its pin. Distances and transit times inherit
  that error, and the transit model is not real routing. Check final candidates in Google Maps at 7 am.
- School distances are straight lines from that same kelurahan center. Bekasi and West Java rank school
  applicants by straight-line distance, while Jakarta uses RT and kelurahan zones, so check the zoning rules of
  the school you have in mind.
- Price per m² uses the reserve price, not the winning bid, which the portal does not publish. The building is
  included, since building size is not listed, so a two-story house on a small plot looks expensive per m². Until
  10 December only lots under Rp 2 billion had their kecamatan recorded, so kecamatan medians in expensive areas lean
  low. A lot far below its median usually has a reason (a partial right, a narrow alley, a dispute, a damaged
  building), and lots more than 60% below get a note saying so.
- The market value comes from asking prices, which usually sit above sale prices, and it ignores the building.
  Treat it as a rough upper bound. Land plots get no market estimate.
- Occupancy, building size, rooms and carport are not published on lelang.go.id. Visit the property and ask the
  bank before bidding.
- Auction rules: the deposit (uang jaminan) must arrive by the day before the auction, the winner must pay in full
  within 5 working days or lose the deposit, and lots are sold as is.

## Project structure

```
index.html          the map (Leaflet 1.9.4, single canvas renderer)
data/lelang.js      open auction lots with location, estimates and risk notes
data/osm.js         stations, BRT stops and toll gates (OpenStreetMap)
data/banjir_rt.js   Jakarta flood history per RT (BPBD), loaded only when the layer is on
data/sekolah.js     schools within 3 km of priority A and B lots, with rankings where known
data/meta.js        build date, reference points and the Jakarta price per m² summary
```

## Run locally

```bash
python -m http.server 8791
```

Then open http://127.0.0.1:8791. Basemap tiles are from Esri; photos are loaded from lelang.go.id.

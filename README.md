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
- Works on a phone and follows the system light or dark theme.

## Filters

Category, priority, distance to the toll gate or minutes to Manggala (either one is enough), maximum market value,
reserve price range, an assumed winning bid above the reserve (to recalculate cash), maximum cash, minimum land
size, days left before the deposit deadline, recently added lots, hide flooded RTs, hide high-risk lots, SHM only,
free text and city. Filters are remembered in the browser. The visible lots can be downloaded as CSV.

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

## Estimates and their limits

- Pins are kelurahan centers, so a house can be 1 to 2 km away from its pin. Distances and transit times inherit
  that error, and the transit model is not real routing. Check final candidates in Google Maps at 7 am.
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
data/meta.js        build date and reference points
```

## Run locally

```bash
python -m http.server 8791
```

Then open http://127.0.0.1:8791. Basemap tiles are from Esri; photos are loaded from lelang.go.id.

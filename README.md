# MainLand — land feasibility screen

Single file, no install, no subscription. Double-click `index.html`.

Built 2026-11-19 after reverse-engineering the REAI demo reel (`instagram.com/reel/Df42qP-gDEf`).
REAI sells this engine as a $3,497 install in your own Claude account. This is the same
method, running locally, on numbers you control.

## Added 2026-12-22 — four modules from the $3D/LiDAR reel (`DhOi604Mk5S`)

- **Terrain Intel (LiDAR)** — a slope-band read of the ground: buildable-acreage score
  (share under 15%), and cut / fill CY split out of the earthwork screen.
- **Septic odds** — per-lot odds a lot will not permit; a field + a repair area (as a % of
  the field) sized per lot; an "expected lots lost" line. Turn it on to subtract the loss
  from the yield.
- **Per-lot inspector** — click any lot on the plan for its card: size, frontage, setbacks,
  building envelope sf, average slope, pad elevation (once a site datum is geocoded), and
  its septic odds.
- **Concept site plan sheet** — a titled, printable sheet: title block, the layout, a
  building/legend key, and a data grid. Prints with the deal.

Turn the septic module on only when the deal is onsite-septic; when it is off it is an
informational screen and does not change the yield.

## What it answers, in order

1. **What the land takes away** — buffer/wetland, steep ground, right-of-way and pond loss.
2. **What the code allows** — min lot size, width, depth. Yield is the *smaller* of the
   area rule and the frontage × depth rule.
3. **What it costs** — line-item horizontal takeoff: street, sewer by depth band, manholes,
   laterals, off-site extension, water + hydrants, storm + inlets, detention, earthwork,
   walls, clearing, dry utilities, contingency, soft costs.
4. **What it returns** — four exits off the same takeoff: hold, paper lots, finished pads,
   build & sell homes. Each with sales, cost, profit, margin, months, peak cash, equity
   multiple, IRR/year.
5. **The verdict** — highest & best use, and whether it clears your target margin. Downside
   and Upside scenarios re-price both revenue (↓8% / ↑8%) and cost (↑6% / ↓3%).

## Two modes

**Subdivision** — the yield + takeoff engine described below. Many lots, street and utility pricing.

**Single lot / one home** — for a custom build on one parcel (Via de Oro, Weathered Stone,
Stone House). Land basis, sitework, soft/entitlement, build $/sf, and two sale prices
(conservative appraisal + contract/ask). Rows: sell the lot vacant, build & sell conservative,
build & sell at contract. Plus a sensitivity table showing profit at $225–$375 per sf, so you
can see exactly where the deal breaks.

Load `deal-1235-weathered-stone.json` for the worked example (Lot 118, Oro Valley).

## How to use it on a real parcel

The calculator does not fetch data. Fill the inputs from documents, in this order:

- **Acres / APN / price** — county assessor + the listing or contract.
- **Buffer / steep** — FEMA FIRM, NHD stream layer, USGS 3DEP relief, county GIS.
- **Min lot sf / width / depth** — the actual zoning code section, not a blog.
- **Street $/LF, sewer depth, off-site LF** — a civil sub's quote or the town's standard.
- **Home price / build $/sf** — three CLOSED comps and a builder's current number.
- Everything you cannot source stays an assumption and is labeled as one on the page.

Then: Print/PDF for the file, Save deal for the JSON, Copy summary for an email.

## Honesty boundary (keep it on anything you send)

Screening only. Not an appraisal, survey, engineering, or legal opinion. Earthwork,
detention, and utility depths are the three lines most likely to be wrong — get borings,
a drainage study, and a utility locate before money goes hard.

## Calibration defaults (replace with local quotes)

- Street $195/LF; ~78 street LF per lot.
- Sewer $72/LF at 0–10 ft, $98 at 10–14, $131 at 14–18, $168 deeper.
- Manholes ~$6,300 at 200 LF spacing; lot laterals 35 LF at $52/LF.
- Off-site sewer $165/LF; water main $60/LF; hydrant $6,500 at 450 ft.
- Detention: 6-in storm × 21% hard surface; pond 4 ft deep at ~4.5% of usable acres.
- Earthwork: `net pad sf × relief ft × 0.08 ÷ 27 = CY`.

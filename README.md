# ECO346 Assignment 3: Data Visualization Techniques for Economists (Fall 2026)

**Roll number:** FA24-BED-071 | **Language:** Python (pandas, geopandas, matplotlib, seaborn, pyproj, shapely)
**Code:** `code/assignment3.ipynb` (runs top to bottom in Google Colab; all data is read from the course repository, no local copies)
**Figures:** all in `figures/` as SVG

## Focus country
N = 071, so k = ((71 - 1) mod 217) + 1 = **71**. Row 71 of `countries.csv` is **Ghana (GHA)**.

---

## Question 1: Joining data to a world map

**1.1 Countries remaining.** After keeping 2023, valid `solar_share_elec`, and removing rows with empty or `OWID_` codes: **210 countries**.

**1.2 Map units (out of 177) that receive a value**

| Join key | Map units with a value |
|---|---|
| ISO_A3 | 167 |
| ISO_A3_EH | **169** (best) |
| ADM0_A3 | 167 |

**1.3 Anti-joins (best key: ISO_A3_EH)**
- Map units with no value (excluding Antarctica): **7**. These are Western Sahara, French Southern and Antarctic Lands, Lesotho, Ukraine, Northern Cyprus, Somaliland and Kosovo.
- Data rows with no map unit: **41** (for example Malta, Singapore, Maldives, Aruba, Hong Kong, Mauritius).

*Explanation (56 words):* ISO_A3 stores -99 for France and Norway, a Natural Earth quirk for countries with overseas territories, so these two never match. ISO_A3_EH holds their real codes. The 41 data rows without a map unit are tiny islands, territories and city-states such as Malta, Singapore and the Maldives. The 1:110m map is too coarse to draw them.

**1.4 Focus country: Ghana.** 2023 solar share: **0.617%**. Ghana has a map unit (ISO_A3_EH = GHA), so it is drawn on the map.

**1.5 Map:** `figures/figure1_equal_earth.svg`. Equal Earth (EPSG:8857), Antarctica excluded, sequential YlOrBr palette, missing data in grey and labelled "No data (grey)".

---

## Question 2: Projections change what a map says

**2.1 Continent share of total area (Antarctica excluded)**

| Continent | Web Mercator, EPSG:3857 (%) | Equal Earth, EPSG:8857 (%) |
|---|---|---|
| Africa | 10.2 | 22.2 |
| Asia | 14.4 | 23.1 |
| Europe | 31.1 | 17.1 |
| North America | 34.6 | 18.1 |
| Oceania | 3.3 | 6.3 |
| South America | 6.4 | 13.2 |
| Seven seas (open ocean) | 0.0 | 0.0 |
| **Total** | 100.0 | 100.0 |

**2.2 Maps:** `figures/figure2_mercator.svg`, `figures/figure2_equal_earth.svg`, and both together in `figures/figure2_side_by_side.svg`. Same data, class breaks, colours and legend.

**2.3 Interpretation (65 words):** Web Mercator stretches land far from the equator. Europe takes 31.1% of total area on a Mercator map, but only 17.1% in Equal Earth. Africa is the opposite: 10.2% in Mercator against 22.2% in Equal Earth. A choropleth uses area to carry weight, and the eye reads larger regions as more important. Equal Earth keeps areas true to size, so a choropleth should use it.

---

## Question 3: Mapping change (2013 to 2023)

**3.1 Results**
- Countries on the map with a calculable change: **169**
- Countries showing a fall: **1** (Slovakia, -0.004 pp). Countries with no change: 20. Countries with a rise: 148.
- Largest increase: **Palestine, +40.000 percentage points** (0.000% in 2013 to 40.000% in 2023). Next: Namibia (+25.503), Lebanon (+22.293).
- Ghana: **+0.617 percentage points** (0.000% in 2013 to 0.617% in 2023).

**3.2 Map:** `figures/figure3_solar_change.svg`. Diverging palette (blue for fall, near-white for no change, light to dark red for increases), grey for missing, Equal Earth.

**3.3 Interpretation (60 words):** Change has a meaningful zero, so I chose a diverging palette. Of 169 countries, 148 rose, 20 did not change and 1 fell (Slovakia, by a tiny amount). Blue, white and red keep these three groups visibly apart. A sequential palette would paint the fall, the zeros and the smallest rises in one pale shade, hiding the sign of change.

---

## Bonus: Dorling cartogram

**Figure:** `figures/bonus_dorling_cartogram.svg`. Each circle is a country, with area proportional to 2023 population (`wdi_multi.csv`, matched on ISO_A3_EH = `iso3`). Colour is the 2023 solar share (same classes as Question 1). 169 circles are drawn, 167 with a solar value (grey if none). Seven map units have no population row and are not drawn: Western Sahara, Falkland Islands, French Southern and Antarctic Lands, Taiwan, Northern Cyprus, Somaliland and Kosovo. Positions start at Equal Earth centroids, and an overlap-removal loop pushes circles apart.

**What it shows (70 words):** The choropleth gives Russia, Canada and Australia huge areas, yet few people live there. The cartogram shifts attention to India, China, the United States, Indonesia, Pakistan and Nigeria. Indonesia and Nigeria generate about 0.2% and 0.3% of electricity from solar, and 37.7% of the mapped population lives where the share is below 5%. Small European countries, hidden on the map, also appear. Ghana, at 0.6%, is a small, pale circle.

---

## Data sources
All read directly from `https://raw.githubusercontent.com/rafi-amiruddin/DVTE/main/data/`:
- `geo/world_ne110.gpkg` (Natural Earth 1:110m world map, 177 units)
- `external/owid_energy_solar.csv` (Our World in Data, from Ember / Energy Institute)
- `countries.csv` (217 economies, used for the focus country)
- `wdi_multi.csv` (World Bank WDI, population 2023)

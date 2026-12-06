# PURE v13 → v14

Two features: (1) compare many sites from one uploaded file; (2) a Greenhouse offtaker with the
financial (economic) URE, and the same financial basis as an option for water reclamation.
Nothing else in the calculations changed: ORC, absorption chiller, CCS and physical-basis water
reclamation give the same metrics as v13 (checked headless on 6 site/case/offtaker combinations).

## 1. Compare Multiple Sites (bottom of the page)
- Upload a CSV or Excel file, one site per row. Required: `State, County, Case, Offtaker`.
  Optional (blank = default): `Waste heat temperature C, ASIC, Used fraction %, Boost, Boosted temperature C,
  Absorption evaporator temperature C, EWIF basis, WR operation, Latitude, Longitude, Water URE basis,
  Water price USD per m3, Electricity price USD per kWh, Tomato price USD per kg, Tomato yield kg per m2 yr,
  Natural gas price USD per Mcf`.
- Offtaker accepts full names or short forms (ORC, absorption, water, CCS, greenhouse).
- Latitude/Longitude pinpoint the site with the v13 isoparametric interpolation.
- The current on-screen selection is the first row of the results; each row reports its own errors in
  `Status` instead of stopping the run. Template and results download as CSV.
- `requirements.txt` now includes `openpyxl` (needed to read .xlsx uploads).

## 2. Financial URE (A. P. Wemhoff, PURE meeting 11/19/2026)
URE' = (C/β − E_in)/E_IT, β = electricity price (USD/kWh), C = money value of the benefit per kWh_IT.

### 2a. Greenhouse food production (new offtaker)
- C_f = value of the tomatoes grown in a greenhouse heated by the delivered waste heat (after any boost);
  E_in = E_boost. Default crop: tomato.
- Greenhouse size: its heating load at the design outdoor temperature equals the delivered heat, so the
  waste heat covers every hour's demand:
  A_f = Q / (K (t_i − t_99)), C_f = A_f × yield × price / 8760.
- Heat loss, ANSI/ASAE EP406.4 (JAN2003), *Heating, Ventilating and Cooling Greenhouses*:
  q = U A_c (t_i − t_o) + ρ c_p N V (t_i − t_o), no solar term (Sec. 4.7).
  - t_i = 16 °C nighttime inside temperature (Sec. 4.7)
  - U = 4.0 W/m²K, double polyethylene (Table 1)
  - N = 1.125 air changes per hour = midpoint of 0.75–1.5 for new double plastic film (Table 2)
  - ρ c_p = 1.2 × 1006 J/m³K
  - A_c/A_f = 1.549 and V/A_f = 5.03 m from the Manitoba Agriculture *Greenhouse Heating and Venting*
    worked example (5-bay double-poly house)
  - K = U A_c/A_f + ρ c_p N V/A_f = 8.09 W per m² floor per K
- t_99: 1st percentile of hourly dry bulb of the climate zone's reference TMYx 2011–2025 station
  (same 15 stations as the v11 water reclamation model); `gh_zone_stats.csv`.
- Yield 48.4 kg/m²/yr = 159,664 t / 330 ha, U.S. greenhouse tomatoes 2003
  (Cook and Calvin 2005, USDA ERS ERR-2, *Greenhouse Tomatoes Change the Dynamics of the North American
  Fresh Tomato Industry*, Table 8).
- Tomato price: USDA ERS Food-at-Home Monthly Area Prices (F-MAP), 2012–2018 file, "Tomatoes, fresh"
  (EFPG 23000), year 2018 (latest in the file), Σ weighted dollars / Σ weighted grams over the 12 months,
  by Census region: Northeast 6.098, Midwest 4.774, South 4.315, West 4.346 USD/kg (National 4.633).
  These are retail prices, so they overstate what a grower receives; the user can enter another price.
- β: state average commercial electricity price, 2024, EIA *Electric Sales, Revenue, and Average Price*,
  Table 4 (cents/kWh ÷ 100).
- Heat below 16 °C cannot heat the greenhouse: URE is left blank with a message.

**Comparison column — value of the heat actually used (avoided natural-gas heating):**
URE_h = (C_h/β − E_boost)/E_IT, C_h = Q × useful share × gas price / (heat content × 293.07107 × η).
- Useful share = mean over 8760 h of min(1, max(0, t_i − t_o)/(t_i − t_99)).
- Gas price: EIA, Price of Natural Gas Sold to Commercial Consumers, annual 2024, by state (USD/Mcf).
- Heat content 1.037 MMBtu/Mcf: EIA, Heat Content of Natural Gas Consumed, U.S. total, 2024.
- η = 0.84: minimum thermal efficiency of gas-fired hot-water boilers 300,000–2,500,000 Btu/h,
  ASHRAE 90.1 Table 6.8.1-6 (as replicated in WAC 51-11C Table C403.3.2(6)).
- The app shows URE (food value) and URE (heat value) side by side, the useful heat share, the
  greenhouse area per kW_IT, ERF × useful share, and a warning.

**Why the warning (attribution):** the greenhouse is sized for the coldest hours, so most of the waste heat
is not needed most of the year (useful share 2% in zone 1A to 33% in zone 8), yet URE (food value) credits
the whole crop to the waste heat. Warm climates therefore give large greenhouses and large URE values
(Dane County WI, Case 12, 45 °C: 3.1 m²/kW_IT, URE 0.64; Miami-Dade FL: 28.8 m²/kW_IT, URE 6.24), while
URE (heat value) is 0.05 and 0.008. Both are reported so the reader can see the difference.

### 2b. Water reclamation, financial basis (option)
- "Water URE basis" selector: Physical (v13, EWIF) or Financial: URE'_w = (C_w/β − E_in)/E_IT,
  C_w = V_w × water price.
- No county water price data are included: the user enters the site's price (USD/m³). β defaults to the
  state commercial electricity price (as above).
- Smart control on the financial basis runs the hours with V_h/E_h > β / water price (L/kWh), read from the
  same smart-control curves as v12/v13. URE_sw stays on the physical basis. The physical URE stays in the
  results table.

## New columns in FCAT_v14.csv
`Census_region, Elec_price_commercial_2024_USD_per_kWh, NG_price_commercial_2024_USD_per_Mcf,
GH_tomato_price_2018_USD_per_kg, GH_t99_C, GH_useful_heat_share` (all other columns identical to v13).

## Tests
- Headless app: 48/48 (v13 = v14 on existing offtakers; greenhouse URE and heat-value URE against a hand
  calculation in 4 counties incl. a price override; heat below 16 °C; financial water URE against the curves).
- Batch: template rows, greenhouse and financial-water rows, and an invalid basis row (reported in Status).

## Limitations
- One reference station per climate zone for t_99 and the useful share.
- Heat loss is sensible only (no latent infiltration load, no solar gain, no thermal screens).
- Tomato price is 2018 retail and not inflation-adjusted; yield is a 2003 national average.
- No minimum supply temperature for greenhouse heating is applied beyond t > 16 °C.

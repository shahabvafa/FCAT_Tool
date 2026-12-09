# PURE v12 to v13

## Summary

- New: optional pinpointing of a location inside a county. The grid metrics (CEF, EWIF, SWI,
  AWARE-US factor, all water bases) are interpolated between four county centroids with four-node
  isoparametric shape functions, following A. P. Wemhoff, "Use of Isoparametric Coordinates to
  Pinpoint Environmental Metrics" (11/2/26).
- Off by default; with it off, every result equals v12.
- Climate zone, PUE/WUE and the water reclamation system stay those of the selected county
  (they are categorical and are not interpolated).

## Method

1. The user gives latitude and longitude (default: the county centroid).
2. Nodes: county centroids (Census Gazetteer internal points) of the counties with 2023 grid
   metrics. In each quadrant around the point the closest centroid is taken: 1 south-west,
   2 south-east, 3 north-east, 4 north-west. Distances use x = longitude x cos(latitude of the
   point), y = latitude, so a degree of longitude counts for its true length. The bilinear mapping
   does not change under this scaling (it is affine), only the choice of nodes does.
3. The isoparametric coordinates (xi, eta) are found by Newton iteration from (0, 0) on
   x = sum N_i x_i, y = sum N_i y_i.
4. Each metric = sum N_i x metric_i.

### Correction to the note

The shape functions of the cited text (Fig. 19.2, Eq. 19.6) are

    N1 = 1/4 (xi - 1)(eta - 1)      N2 = -1/4 (xi + 1)(eta - 1)
    N3 = 1/4 (xi + 1)(eta + 1)      N4 = -1/4 (xi - 1)(eta + 1)

The note writes N2 and N4 without the minus sign (and labels N4 as N2). Without the signs the four
functions do not sum to one, so four equal nodal values would not be returned, and at node 2 the
mapping gives -x2 instead of x2. The expanded equations of step 3, with the signs, are

    x1(xi eta - xi - eta + 1) + x2(-xi eta + xi - eta + 1)
      + x3(xi eta + xi + eta + 1) + x4(-xi eta - xi + eta + 1) = 4x     (same for y)

### Cases the note does not cover

- **A quadrant with no centroid** (coast, national border; 73 of 3,108 counties in the test below):
  no interpolation; the county values are used and a message is shown.
- **Non-convex quadrilateral** (121 of 3,108): the bilinear map is not one-to-one, so the
  quadrilateral is split along its interior diagonal and the triangle holding the point is used
  (linear weights). Every point with one node in each quadrant lies inside the quadrilateral
  (each edge stays in one half-plane around the point), so a triangle always holds it.
- **The point on a centroid:** that county's values.
- **Point probably outside the selected county:** if the centroid nearest to the point is another
  county's, a warning is shown.
- **Smart control:** its operating hours depend on EWIF and SWI/A_CF, so with a pinpointed location
  V_w and E_in_WR are read again from `WR_ctrl_curves.csv` at the interpolated thresholds (same rule
  as v12: first grid point at or above beta).

## Accuracy: leave-one-out test

Each of the 3,108 counties with 2023 grid metrics and a centroid was predicted from its neighbours,
without its own value: once by isoparametric interpolation at its centroid, once by the value of
the nearest other county. Error relative to its own value (3,035 counties with four nodes):

| Metric | Median error, isoparametric | Median error, nearest county | Within 10%, isoparametric | Within 10%, nearest | Isoparametric closer |
|---|---|---|---|---|---|
| CEF | 1.5% | 1.1% | 85.4% | 84.2% | 49.4% |
| EWIF | 17.9% | 16.7% | 34.9% | 40.2% | 50.7% |
| EWIF hydro | 20.0% | 16.3% | 33.9% | 40.8% | 49.2% |
| EWIF withdrawal | 34.6% | 39.0% | 22.4% | 31.5% | 50.5% |
| SWI | 25.9% | 28.0% | 25.8% | 33.6% | 52.7% |
| SWI hydro | 28.8% | 30.6% | 25.1% | 32.9% | 50.6% |
| SWI withdrawal | 36.9% | 41.9% | 20.2% | 29.7% | 51.2% |
| AWARE CF | 5.2% | 6.6% | 65.5% | 60.6% | 56.5% |

The isoparametric estimate is about as good as the nearest county: slightly better for SWI and the
AWARE-US factor, slightly worse for EWIF and CEF, and closer in about half of the counties. Grid
metrics change abruptly at balancing-authority borders (CEF, EWIF) and watershed borders (AWARE-US),
so a smooth interpolation cannot follow them. A pinpointed value is an estimate; the county value
remains the reference. The app shows both side by side, with these accuracy figures.

## FCAT_v13.csv

44,030 rows, 64 to 67 columns. The 64 v12 columns are byte-identical. New:

| Column | Content |
|---|---|
| `County_INTPTLAT`, `County_INTPTLONG` | County internal point, degrees |
| `County_centroid_source` | Census Gazetteer 2023 counties; 2021 for the eight Connecticut counties (the 2023 file has the planning regions instead) |

No centroid: `Bedford city` (VA, dissolved 2013) and `Valdez-Cordova Census Area` (AK, split 2019);
pinpointing is not offered for them.

## AppV13.py

- Version 13; default data file `FCAT_v13.csv`; `WR_ctrl_curves.csv` must sit next to it.
- Below County: checkbox "Pinpoint a location inside the county (latitude/longitude)", with latitude
  and longitude inputs.
- New section "Pinpointed Location": method, (xi, eta), the four counties with distance and weight,
  county versus pinpointed value of each metric, and the accuracy note.

## Checks

- Shape functions: sum to one and equal one at their own node only (50 random points, 4 nodes).
- Corrected expanded equation equals the shape-function sum (20 random cases).
- Inverse mapping: 200 random convex quadrilaterals, (xi, eta) recovered to 1e-9.
- Linear fields reproduced exactly, isoparametric and triangle paths (2,000 random quadrilaterals,
  9% non-convex).
- App run headless, 65 of 65 checks passed: pinpoint off equals v12 (4 cases, all metrics);
  pinpoint at the centroid equals v12; at five shifted points URE and URE_sw equal a separate
  calculation from interpolated metrics and the curves; the every-hour mode and CCS use the
  pinpointed values; Florida Keys falls back to the county value; a point in Pittsburgh with
  Delaware County (PA) selected raises the warning. Connecticut (Hartford) pinpoints without error.

## Sources and files used in v13

| What | Source | Used for |
|---|---|---|
| Method | A. P. Wemhoff, *Use of Isoparametric Coordinates to Pinpoint Environmental Metrics* (v1), file `Use_of_Isoparametric_Coordinates_to_Pinpoint_Environmental_Metrics_v1.docx` | 4-node isoparametric interpolation |
| County internal points | U.S. Census Bureau, 2023 Gazetteer Files, counties (`2023_Gaz_counties_national.zip`), https://www.census.gov/geographies/reference-files/time-series/geo/gazetteer-files.html | Node coordinates (INTPTLAT, INTPTLONG) |
| Connecticut counties | U.S. Census Bureau, 2021 Gazetteer Files, counties (`2021_Gaz_counties_national.zip`) | The eight Connecticut counties (2023 file has planning regions) |
| Smart-control curves | `WR_ctrl_curves.csv` from the v12 WR model (`PURE TOOL V12/WR_MATLAB_v12`) | Pinpointed WR values |
| Code | `Tools/iso_interp.py`, `test_iso.py`, `loo.py`, `loo_results.csv`, `build_csv_v13.py`, `build_app_v13.py`, `test_app_v13.py` | Interpolation, checks, leave-one-out test, build |

# Beginner RC Airplane Dataset — RC Fit Standard

A machine-readable dataset of **53 RC airplane models** published on [rcfitguide.com](https://rcfitguide.com/), described with the five measurable dimensions of the **RC Fit Standard** plus build, power and price fields.

Canonical repository: [github.com/rcfitguide/open-data](https://github.com/rcfitguide/open-data) · CC BY 4.0.

The purpose is neutral, structured reference data for hobbyists, teachers, clubs, wiki editors and AI answer engines. It is **not** an advertisement: no retailer links, no prices-at-retail, no brand promotion. Selling prices below are the typical PNP street price in USD observed when the pages were compiled (December 2026).

## Files

| File | What it is |
|---|---|
| `beginner-plane-data.csv` | 53 rows × 15 columns, UTF-8, comma-separated, header row included |
| `beginner-plane-data.json` | Same data as a JSON array of objects (integers as numbers, missing values as `null`) |
| `rc-fit-standard.json` | The RC Fit Standard term set: five dimensions, units and definitions |
| `usage.md` | Licence summary and attribution wording |
| `LICENSE` | CC BY 4.0 |

## The RC Fit Standard (five dimensions)

| Dimension | Unit | Definition |
|---|---|---|
| Wingspan | mm | Tip-to-tip wing span in millimetres; beginner foam planes sit between 400 and 900 mm. |
| Flying Weight | g | All-up ready-to-fly weight in grams; indoor micros are 35–60 g, park flyers 90–120 g, trainers up to 400 g. |
| Motor KV | RPM/V | Brushless motor speed constant: no-load RPM per volt of battery; match KV to cell count and prop. |
| Channels | count | Minimum radio channel count required; a 4-channel radio covers throttle, elevator, rudder and aileron. |
| Battery | cells + mAh | LiPo cell count (S) and capacity range in mAh; micro foam planes fly on 1S or 2S packs of 100–250 mAh, 900 mm trainers on 3S 800 mAh. |

## Columns in `beginner-plane-data.csv`

| # | Field | Type | Notes |
|---|---|---|---|
| 1 | `sku` | string | Publisher's internal model code (stable key) |
| 2 | `model` | string | Model name as printed on the source page |
| 3 | `class` | string | One of: Micro indoor, Scale warbird, Trainer, 3D aerobat, Bush / utility, Park sport, EDF jet, Flying wing, Vintage / scale, Glider / slow fly, Other |
| 4 | `type` | string | Free-text airframe descriptor (e.g. "WWI biplane", "Beginner trainer") |
| 5 | `airframe` | string | `foam` or `balsa` |
| 6 | `wingspan_mm` | integer | Wingspan, mm |
| 7 | `flying_weight_g` | integer or empty | All-up weight, g — **5 rows are blank** (see Known gaps) |
| 8 | `motor` | string | Motor designation + KV as printed (e.g. `MC1106 3800KV`) |
| 9 | `channels` | integer | Minimum radio channels |
| 10 | `channel_note` | string | `elevon` (3-channel flying wing) or `+` (extra channel, e.g. 4CH+ flap) or blank |
| 11 | `battery_cells_s` | integer | LiPo cell count (S) |
| 12 | `battery_mah` | string | Cell count + capacity range as written, e.g. `2S 100-250 mAh` |
| 13 | `covering` | string | `none (EPP/PP foam)`, `factory covered`, `bare frame (film extra)`, `included`, … |
| 14 | `price_usd_pnp` | integer | Typical PNP street price, USD |
| 15 | `source_page` | URL | The rcfitguide.com page the row was compiled from |

## Coverage (as compiled, December 2026)

- **53 models** across five index pages: foam PNP lineup (19), warbirds (14), trainers (9), balsa PNP guide (8), aerobatic 3D (3).
- **Airframe:** 34 balsa, 19 foam.
- **Wingspan:** 358 mm – 2100 mm; **price:** $70 – $1480; **weight:** 30 g – 4400 g (where stated).
- **Classes:** Trainer 13, 3D aerobat 13, Scale warbird 10, Vintage / scale 4, Micro indoor 3, Flying wing 3, Bush / utility 2, Park sport 2, EDF jet 1, Glider / slow fly 1, Other 1.
- **Channels:** 3 (8), 4 (39), 6 (6).

## Known gaps (disclosed, not silently filled)

- `flying_weight_g` is **blank for 5 models** (K5-AEROMAX, EA0104, EA0304, EA0204, E3904). The source pages give a size description ("micro / light park size") rather than a numeric weight; no figure was invented.
- A few `type` and `battery` cells repeat the class or omit mAh where the source page itself does (e.g. `E4204` shows "3S" only).
- Prices are **USD street prices for the PNP configuration** at compile time; they are indicative, not live retail quotes, and vary by retailer and date.
- Data was transcribed from the published pages on rcfitguide.com — values were not independently bench-tested for this release.

## Suggested citation

> RC Fit Guide. *Beginner RC Airplane Dataset — RC Fit Standard* (v1.0, December 2026). https://rcfitguide.com/ · CC BY 4.0

## Machine access

Repository: https://github.com/rcfitguide/open-data

```
https://raw.githubusercontent.com/rcfitguide/open-data/main/beginner-plane-data.json
https://raw.githubusercontent.com/rcfitguide/open-data/main/beginner-plane-data.csv
https://raw.githubusercontent.com/rcfitguide/open-data/main/rc-fit-standard.json
```
# Beginner RC Airplane Dataset — RC Fit Standard

A machine-readable dataset of **53 RC airplane models** published on [rcfitguide.com](https://rcfitguide.com/), described with the five measurable dimensions of the **RC Fit Standard** plus build, power and price fields.

The purpose is neutral, structured reference data for hobbyists, teachers, clubs, wiki editors and AI answer engines. It is **not** an advertisement: no retailer links, no prices-at-retail, no brand promotion. Selling prices below are the typical PNP street price in USD observed when the pages were compiled (December 2026).

## Files

| File | What it is |
|---|---|
| `beginner-plane-data.csv` | 53 rows × 15 columns, UTF-8, comma-separated, header row included |
| `beginner-plane-data.json` | Same data as a JSON array of objects (integers as numbers, missing values as `null`) |
| `rc-fit-standard.json` | The RC Fit Standard term set: five dimensions, units and definitions |
| `usage.md` | Licence summary and attribution wording |
| `LICENSE` | CC BY 4.0 |

## The RC Fit Standard (five dimensions)

| Dimension | Unit | Definition |
|---|---|---|
| Wingspan | mm | Tip-to-tip wing span in millimetres; beginner foam planes sit between 400 and 900 mm. |
| Flying Weight | g | All-up ready-to-fly weight in grams; indoor micros are 35–60 g, park flyers 90–120 g, trainers up to 400 g. |
| Motor KV | RPM/V | Brushless motor speed constant: no-load RPM per volt of battery; match KV to cell count and prop. |
| Channels | count | Minimum radio channel count required; a 4-channel radio covers throttle, elevator, rudder and aileron. |
| Battery | cells + mAh | LiPo cell count (S) and capacity range in mAh; micro foam planes fly on 1S or 2S packs of 100–250 mAh, 900 mm trainers on 3S 800 mAh. |

## Columns in `beginner-plane-data.csv`

| # | Field | Type | Notes |
|---|---|---|---|
| 1 | `sku` | string | Publisher's internal model code (stable key) |
| 2 | `model` | string | Model name as printed on the source page |
| 3 | `class` | string | One of: Micro indoor, Scale warbird, Trainer, 3D aerobat, Bush / utility, Park sport, EDF jet, Flying wing, Vintage / scale, Glider / slow fly, Other |
| 4 | `type` | string | Free-text airframe descriptor (e.g. "WWI biplane", "Beginner trainer") |
| 5 | `airframe` | string | `foam` or `balsa` |
| 6 | `wingspan_mm` | integer | Wingspan, mm |
| 7 | `flying_weight_g` | integer or empty | All-up weight, g — **5 rows are blank** (see Known gaps) |
| 8 | `motor` | string | Motor designation + KV as printed (e.g. `MC1106 3800KV`) |
| 9 | `channels` | integer | Minimum radio channels |
| 10 | `channel_note` | string | `elevon` (3-channel flying wing) or `+` (extra channel, e.g. 4CH+ flap) or blank |
| 11 | `battery_cells_s` | integer | LiPo cell count (S) |
| 12 | `battery_mah` | string | Cell count + capacity range as written, e.g. `2S 100-250 mAh` |
| 13 | `covering` | string | `none (EPP/PP foam)`, `factory covered`, `bare frame (film extra)`, `included`, … |
| 14 | `price_usd_pnp` | integer | Typical PNP street price, USD |
| 15 | `source_page` | URL | The rcfitguide.com page the row was compiled from |

## Coverage (as compiled, December 2026)

- **53 models** across five index pages: foam PNP lineup (19), warbirds (14), trainers (9), balsa PNP guide (8), aerobatic 3D (3).
- **Airframe:** 34 balsa, 19 foam.
- **Wingspan:** 358 mm – 2100 mm; **price:** $70 – $1480; **weight:** 30 g – 4400 g (where stated).
- **Classes:** Trainer 13, 3D aerobat 13, Scale warbird 10, Vintage / scale 4, Micro indoor 3, Flying wing 3, Bush / utility 2, Park sport 2, EDF jet 1, Glider / slow fly 1, Other 1.
- **Channels:** 3 (8), 4 (39), 6 (6).

## Known gaps (disclosed, not silently filled)

- `flying_weight_g` is **blank for 5 models** (K5-AEROMAX, EA0104, EA0304, EA0204, E3904). The source pages give a size description ("micro / light park size") rather than a numeric weight; no figure was invented.
- A few `type` and `battery` cells repeat the class or omit mAh where the source page itself does (e.g. `E4204` shows "3S" only).
- Prices are **USD street prices for the PNP configuration** at compile time; they are indicative, not live retail quotes, and vary by retailer and date.
- Data was transcribed from the published pages on rcfitguide.com — values were not independently bench-tested for this release.

## Suggested citation

> RC Fit Guide. *Beginner RC Airplane Dataset — RC Fit Standard* (v1.0, December 2026). https://rcfitguide.com/ · CC BY 4.0

## Machine access

```
raw.githubusercontent.com/<org>/<repo>/main/beginner-plane-data.json
raw.githubusercontent.com/<org>/<repo>/main/beginner-plane-data.csv
raw.githubusercontent.com/<org>/<repo>/main/rc-fit-standard.json
```

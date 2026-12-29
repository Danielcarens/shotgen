#Debug Test Data Generator

A free web tool for generating randomized compaction test field data. No installation, no server, no account required — just open the link and use it. Used for debugging purposes on Excel files. Use by your own risk.

**Live at [shotgen.site](https://shotgen.site)**

---

## What it does

Generates pseudo-random **Dry Density (pcf)** and **Percent Moisture (%)** values for up to three materials, and outputs a formatted `.xlsx` file matching a standard compaction test field data template.

Values are distributed according to real-world compaction behavior:
- Weight values stay within your specified compaction limits
- Moisture values are distributed relative to optimum moisture
- For weights in the top 35% of the range, moisture is centered on the optimum about 50% of the time
- No out-of-range values are generated on purpose

---

## How to use

1. Select how many materials (1, 2, or 3)
2. Enter parameters for each material:
   - Optimum Moisture (%)
   - Max Dry Weight (pcf)
   - Moisture Lower and Upper offsets
   - Compaction Lower and Upper limits (% of Max Weight)
3. Set the number of rows to generate (up to 363)
4. Adjust tightness sliders to control how spread out values are
5. Click **Generate & Download Excel**

---

## Parameters explained

| Parameter | Description |
|---|---|
| Optimum Moisture | Target moisture value for the material |
| Moisture Lower Limit | Offset below optimum that defines the lower bound (e.g. 2 = Optimum − 2%) |
| Moisture Upper Limit | Offset above optimum that defines the upper bound (e.g. 2 = Optimum + 2%) |
| Max Dry Weight | Maximum achievable dry density (pcf) for the material |
| Compaction Lower Limit | Minimum acceptable compaction as % of Max Weight |
| Compaction Upper Limit | Maximum acceptable compaction as % of Max Weight |
| Weight Tightness | Controls how tightly weight values cluster within compaction limits |
| Moisture Tightness | Controls how tightly moisture values cluster within moisture limits |

---

## Output

A `.xlsx` file formatted to match the standard compaction field test template, with:
- Material parameters filled in the header section
- Generated data rows for each active material
- Result columns of each extra material placed right after the previous one, with the same merged columns and widths
- "TEST DATA – NOT FIELD RESULTS" in the print header, above each material's results, and in every data row

---

## Scripts

Everything lives in `index.html`. There is no build step, no server, and nothing is loaded from the network.

| Script | What it does |
|---|---|
| JSZip 3.10.1 (embedded) | Opens the `.xlsx` template and packs the finished file. Third-party library, MIT or GPLv3 |
| `TEMPLATE_B64` | The blank Excel template, stored in the page as Base64 text |
| App code (plain JavaScript) | Reads the form, generates the values, and writes them into the template |

Main functions in the app code:

| Function | Role |
|---|---|
| `toggleMat` | Shows or hides Materials 2 and 3. Material 1 is always on |
| `getMats` | Reads each active material's parameters from the form |
| `validate` | Checks that the row count is 1 to 363 and that the material limits make sense |
| `generateData` | Generates the density and moisture values for one material |
| `generateXlsx` | Fills the template's `sheet1.xml` and builds the output file |
| `layoutMaterials` | Places the extra materials and writes the test data mark |
| `handleGenerate` | Runs the steps above and downloads `field_test_data.xlsx` |

`normalRandom` is also in the code, but nothing calls it.

---

## Internal tuning

These values are fixed inside `generateData`. Only the limits and the two tightness sliders can be changed from the page. The output is synthetic: it comes from `Math.random()` and these rules, not from measurements, so it must not be used as field test results.

### Value ranges

| Setting | Density | Moisture |
|---|---|---|
| Lower bound | Max Dry Weight × Compaction Lower Limit | Optimum − lower offset |
| Upper bound | Max Dry Weight × Compaction Upper Limit, never above 99.4% of Max Dry Weight | Optimum + upper offset |
| Distribution | Triangular | Triangular |
| Most likely value (mode) | 60% of the way up the range | 45% of the way up the range |
| Reach below / above the mode | 60% / 40% of the range ÷ tightness | 55% / 55% of the range ÷ tightness |
| Rounding | 1 decimal | 1 decimal |

Values are kept inside the bounds before rounding, so no out-of-range values are generated on purpose.

**Tightness** runs from 0.5 to 3 (default 1). Higher values narrow the range around the mode. Settings below 1 give the same result as 1, because the range already reaches the limits.

### Density and moisture link

When a density falls in the top 35% of its range, there is a 50% chance that the moisture mode moves from its usual position to the optimum.

### Repeat rules

Each value is drawn again when it breaks one of these rules:

| Rule | Compared with | Chance of redrawing |
|---|---|---|
| Within 0.1 of a recent value | Last 5 values | 99% |
| Same decimal digit as a recent value | Last 4 values | 99% |
| Whole-number part differs by 1 or less | Previous value | 75%, only when the range after tightness spans 2.0 or more |

After 60 draws, the last value is accepted as it is.

### Excel output

- Material parameters go in rows 6 to 8, and data starts at row 18.
- Material 1 uses the template's own columns: density in `BL` and moisture in `BS`.
- Each extra material repeats only the result columns (`BL:BZ`, 15 sheet columns), starting at `CA` and `CP`. The template's blank `CA:CJ` columns are dropped from row 13 down when there is more than one material.
- The template's hidden helper columns, from `CK` on, move past the last material.
- Material 1 keeps the template's formula for the `*` flag. Materials 2 and 3 get a fixed `*` on every row, whatever the value.

---

## Offline use

The tool is fully self-contained. Download `index.html` and open it in any browser — no internet connection required.

---

## License

MIT License — © Daniel Carens

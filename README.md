# Tea plantation wages and in-kind benefits: documentary dataset

This workbook contains the documentary tables, source-linked wage inputs, comparative legal coding and calculations accompanying the manuscript **Universal Coverage, Unequal Protection: Minimum Wages, In-Kind Benefits and Legal Fragmentation in India’s Tea Plantations**, by Roma Pradhan and Ambika R. Nair.

## Scope

The study examines selected documentary materials concerning tea plantations in Assam, West Bengal and Kerala during **1 January 2015–30 June 2026**. It uses legislation, wage instruments, a judgment, official audit material and sectoral statistics. The workbook also contains comparative legal coding concerning ILO standards and South Africa.

The observations are documentary records and analytical comparisons. The workbook contains no worker interviews, individual payroll records or survey responses. The selected materials are not a complete census of Indian tea estates or wage instruments. Instrument status, effective period, worker category and source limitations must be retained when interpreting the figures.

## Files

- **Tea_plantation_documentary_dataset.xlsx** — the original analytical workbook, including all 11 worksheets and its existing formulas and stored results.
- **README.md** — this description of the workbook and instructions for interpreting it.

The workbook has been preserved without changes to its values, formulas, labels or formatting. It can be opened in spreadsheet software that supports the XLSX format.

## Worksheet guide

The row counts below exclude the column-header row. Several sheets contain summaries or subtotals; the counts must not be interpreted as numbers of independent observations or participants.

| Worksheet | Rows | Contents |
| --- | ---: | --- |
| Table_1 | 5 | Documentary case matrix: jurisdiction, source, legal status at the study cut-off, coded wage dimensions and evidentiary function. |
| Table_2 | 13 | Assam cash and assigned benefit values, analytical classifications and treatment under the manuscript’s proposed test, including total and package rows. |
| Table_3 | 5 | Comparative rates for the two Assam valleys, West Bengal, Kerala’s 2025 final instrument and Kerala’s 2026 preliminary proposal. |
| Table_4 | 7 | Qualitative legal comparison across regulatory issues, Indian law, ILO and South African benchmarks, and protective implications. |
| Assam_cash_history | 7 | Historical cash rates, effective dates, wage-setting events and source locators. |
| Assam_package_inputs | 11 | Nine assigned benefit components and two cash inputs used for the Assam package calculations. |
| West_Bengal_rates | 7 | Rates and periods reported in the cited judgment, with distinctions between effective dates, memorandum dates and periods. |
| Kerala_piece_inputs | 4 | Two seasonal calculations for the 2025 final instrument and two for the 2026 preliminary proposal. |
| Calculations | 9 | Relative cash-rate comparisons, component subtotals, declared packages and cash-share calculations. |
| Context_values | 7 | Contextual sector counts, percentages and the South African hourly rate cited in the manuscript. |
| Sources | 16 | Source IDs, document descriptions, locators, public URLs where supplied, and provenance notes. |

## Reading the data

### Values, units and dates

Indian cash rates and Assam assigned benefit values are in Indian rupees per day or per worker-day, as indicated by the relevant headers. In `Kerala_piece_inputs`, time rates, guaranteed components and calculated totals are in INR/day; standard output is in kg/day; piece rates are in INR/kg. The South African contextual rate is in ZAR/hour and is not a like-for-like daily-rate comparison.

Percentages in `Calculations` are stored as percentage values: for example, `91.2` with the unit `%` means 91.2 per cent. Counts, percentages and currencies in `Context_values` must be interpreted using that sheet’s `Unit` column.

Dates have different meanings across the source records. In particular, the `Date type` column in `West_Bengal_rates` distinguishes an effective date from a memorandum date or a less precisely established period. Preserve these distinctions; a missing precise date is not a zero or an inferred date.

### Sources and analytical coding

`Source ID` and `Source IDs` link records to entries S01–S16 in `Sources`. Read each record’s locator and scope/provenance note alongside its numerical value. URLs are recorded as text. Two source entries, S13 and S15, contain document descriptions and locators but no direct URL in the original workbook.

Source-transcribed amounts, spreadsheet calculations and the authors’ legal interpretations serve different purposes. Columns such as `Prima facie category`, `Treatment under the proposed test`, `Principal protective risk` and `Protective implication` contain analytical classifications. They should not be treated as findings of a court or as additional observations of workers’ actual receipts.

Legal status is part of the data. Kerala’s 2026 figures are explicitly coded as a preliminary proposal. Interim notifications, advisories, final notifications and proposals should not be combined as if they had identical legal effect.

The cash history and declared-package inputs are drawn from different source tables. For example, the Assam historical cash series uses CAG Table 5.1, while the package inputs use CAG Table 5.2. Their cash values should not be substituted for one another.

## Calculations

The `Calculations` worksheet retains formulas linked to the relevant input sheets and a written `Method` for each measure. The four seasonal calculations in `Kerala_piece_inputs` use:

**Calculated daily amount = guaranteed daily component + standard daily output × piece rate per kilogram.**

For the 2025 entries, both seasonal formulas produce INR 349.306 before rounding. For the 2026 proposal, the seasonal results are INR 392.322 and INR 392.326 before rounding. Use the underlying precision when reproducing the analysis and state the rounding convention when displaying monetary amounts.

Table worksheets include presentation values and descriptive text. Use the numerical input sheets and formulas for recalculation. Recalculating the workbook does not update the study cut-off or incorporate later legal instruments.

## File integrity

Original workbook size: **18,467 bytes**.

SHA-256 of `Tea_plantation_documentary_dataset.xlsx`:

`79f570f0a4780fab900bcbec5f1a9210b6c2130227b607c04ce4641ac4823dec`

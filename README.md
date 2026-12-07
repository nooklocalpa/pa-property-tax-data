# Pennsylvania Property Tax Data (NookLocal)

Two tables of Pennsylvania property-tax data, compiled by [NookLocal](https://www.nooklocal.com) from official state sources. NookLocal publishes Pennsylvania property-tax, school-district, and town data for homeowners and people deciding where to live.

## Files

### `pa-school-property-tax-rates-2026-27.csv`

School property tax (real estate millage) rates for all 500 Pennsylvania school districts, 2026-27, with the 2025-26 rate for comparison. 599 rows: a district that spans more than one county has one row per county, and a few districts with special rates have an extra row (see `rate_note`).

Browse it with a calculator: [Pennsylvania School Property Tax Rates 2026-27](https://www.nooklocal.com/pa-school-tax-rates)

| Column | Meaning |
|---|---|
| `aun` | Administrative Unit Number, PDE's district ID |
| `school_district` | District name |
| `county` | County the row applies to |
| `rate_note` | Special-rate label (e.g. split land/building rate), blank otherwise |
| `millage_2026_27` | School real estate tax rate, mills, 2026-27 |
| `millage_2025_26` | Same, 2025-26 (blank where not comparable, e.g. after a reassessment) |
| `millage_change_pct` | Percent change in millage, year over year |
| `county_common_level_ratio_pct` | The county's Common Level Ratio, 2026-27 |
| `effective_tax_rate_pct` | NookLocal calculation: millage × Common Level Ratio, as a percent of market value |
| `est_annual_school_tax_on_400k_home_usd` | NookLocal calculation: school tax on a home with a $400,000 market value, before any Homestead Exclusion |
| `note` | Notes on the row |

### `pa-common-level-ratio-history-2017-2027.csv`

Common Level Ratio (CLR) history for all 67 Pennsylvania counties, 2017-18 through 2026-27. Counties that changed their assessment base mid-year have half-year periods (e.g. `Jul–Dec 2025`).

Browse it with a converter: [Pennsylvania Common Level Ratio by County](https://www.nooklocal.com/pennsylvania-common-level-ratio)

| Column | Meaning |
|---|---|
| `county` | County |
| `period` | CLR period |
| `effective_from`, `effective_to` | Dates the ratio applies |
| `clr_factor` | Real estate valuation factor (multiply assessed value by this to estimate market value) |
| `common_level_ratio_pct` | Common Level Ratio, percent |
| `last_countywide_reassessment_year` | Most recent countywide assessment base change (Bucks County: 1972) |

## Sources

- School millage: Pennsylvania Department of Education, Financial Data Elements, "2026-27 Real Estate Tax Rates" and "2025-26 Real Estate Tax Rates". Pittsburgh Public Schools and Scranton SD use calendar-year 2026 rates from district and city tax notices.
- Common Level Ratios and valuation factors: Pennsylvania Department of Revenue, "Common Level Ratio (CLR) Real Estate Valuation Factors" (July 2026 release, based on State Tax Equalization Board sales data).

Data checked 2026-11-24. NookLocal refreshes the school rates each fall when PDE publishes the next year's file, and the CLRs each July.

## License and citation

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You can share and adapt the data, including commercially, as long as you credit NookLocal with a link:

> Source: NookLocal, Pennsylvania Property Tax Data, https://www.nooklocal.com

Questions or corrections: hello@nooklocal.com

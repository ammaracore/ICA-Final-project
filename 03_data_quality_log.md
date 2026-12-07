# Data Quality Log

## File inspected
`table_13b_national_1.xlsx` — Pakistan Census 2023, Table 13(b): total population and literacy rate for special age groups by rural/urban and sex. 12 columns and 820 rows: 4 title/header rows, 96 section-label rows (province, locality, sex) and 720 data rows. After reshaping, the data table has 72 groups (6 areas × 3 localities × 4 sex categories) × 10 indicators = 720 rows. 

## Checks and results
| Check | Method / rule | Result | Decision |
|---|---|---|---|
| Row and column count | Inspect shape | 820 non-empty rows, 12 columns; 720 data rows after removing title and section-label rows | Recorded |
| Layout | Inspect structure | Province, locality and sex appear as section-label rows, not columns; headers span two rows | Reshaped to one row per province × locality × sex × indicator |
| Missing values | Count blanks and placeholder symbols by column | No blank cells in the data. 504 cells contain the placeholder "-", all in the age-5 column. 0 in the `>18` column | Age-5 column not used; no imputation needed |
| Duplicate records | Check duplicate rows | 0 duplicate rows | No rows removed |
| Duplicate keys | Check uniqueness of province + locality + sex + indicator | 720 unique combinations (72 groups × 10 indicators) | Accepted |
| Data types | Inspect and convert as needed | Labels are text; the `>18` column is numeric (counts and percentages); the age-5 column mixes numbers and "-" text | Accepted for `>18`; "-" would be set to missing if that column were used |
| Plausible ranges | Literate % must be between 0 and 100; literate count must not exceed population | `>18` Literate % ranges from 19.76 to 88.00; literate ≤ population in all 72 groups | Accepted |
| Internal consistency | Recompute Literate ÷ Population × 100 and compare with published Literate % | Matches in all 72 groups (largest difference below 0.000001) | Published Literate % accepted |
| Totals add up | Check rural + urban = all localities; male + female + transgender = all sexes; five provincial-level units = Pakistan | All sums match for population and literate counts | Accepted |
| Units | Confirm column meanings | Population and Literate are counts of persons; Literate % is the percentage of the age group that is literate; gaps are in percentage points | Recorded |

## Cleaning decisions
No values were corrected. Changes were made for analysis only:
- Reshaped the sheet into a long table by carrying the province, locality and sex labels down from the section-label rows.
- Kept only the columns with age >15 for calculating the adult literacy rate.
- Kept Male and Female rows only, because the research question compares males and females. 
- Kept the "All localities" and "All sexes" rows as reference totals. The comparison uses the Rural and Urban rows for Khyber Pakhtunkhwa, Punjab, Sindh, Balochistan and Islamabad Capital Territory (ICT).
- Created one derived measure: gap = urban Literate % minus rural Literate %, in percentage points, by province and sex.

For any further change, document the change, the reason, and the number of affected rows.

## Remaining concerns

- Azad Jammu and Kashmir and Gilgit-Baltistan are not in the file, so "provinces" here means the four provinces plus ICT. ICT is a federal territory, not a province.
- A small gap can mean both areas are equally low (for example, female literacy in Balochistan) rather than equally high. Report rural and urban levels beside every gap.
- The census counts the whole population, so there is no sampling error and significance tests are not needed. Differences between provinces are descriptive and do not show causes.
- Rural and urban classifications follow the census, and the file gives no detail on how they were assigned.

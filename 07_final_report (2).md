# Final Report: What Can a Small Sample Tell Us About Household Electricity Use?

**Team:** 101444-1
**Dataset:** table_13b_national.xlsx (Census-2023 — Table 13(b): Total Population and Literacy Rate for Special Age Group by Rural/Urban and Sex), cleaned to clean_data.xlsx 
**Status:** ica.ipynb

## Executive summary
Using cleaned Census-2023 records across five regions (KHYBER PAKHTUNKHWA, PUNJAB, SINDH, BALOCHISTAN, and ISLAMABAD CAPITAL TERRITORY) for MALE and FEMALE groups, urban areas show higher literacy rates than rural areas, and male literacy rates exceed female literacy rates across every region and locality type. The widest overall gender literacy gap appears in Khyber Pakhtunkhwa (29.5 percentage points), while Islamabad Capital Territory has the smallest overall gap (10.4 percentage points).

## Research question
How do literacy rates and male–female literacy gaps differ across regions, rural/urban localities, and sex in the cleaned Census-2023 dataset?

## Data and method
Raw data & cleaning: Loaded table_13b_national.xlsx (819 rows, 12 columns), dropped unused Unnamed columns, removed header/index rows 1 and 2, extracted Province, Locality (ALL LOCALITIES, RURAL, URBAN), and Sex (MALE, FEMALE), excluded PAKISTAN aggregate rows, converted age columns (Age_15_24, Age_25_40, Age_41_60, Age_60_plus) to numeric values, and exported clean_data.xlsx (300 rows, 8 columns).

Analysis: Added a Total column summing the four age groups, filtered to Population and Literate indicators, built pivot tables, calculated (Literate / Population) * 100 (rounded to 1 decimal place), and measured gender gaps as Male literacy % - Female literacy %.

## Example findings
By locality (overall across regions):

ALL LOCALITIES: Male 65.9%, Female 49.1%

RURAL: Male 58.3%, Female 37.2%

URBAN: Male 76.5%, Female 66.8%

Overall literacy by region and sex (ALL LOCALITIES):

ISLAMABAD CAPITAL TERRITORY: Male 87.3%, Female 76.9%

PUNJAB: Male 69.4%, Female 56.0%

SINDH: Male 63.1%, Female 47.9%

KHYBER PAKHTUNKHWA: Male 61.5%, Female 32.0%

BALOCHISTAN: Male 49.4%, Female 29.9%

Gender literacy gap (Male % - Female %):

Overall: KHYBER PAKHTUNKHWA (29.5), BALOCHISTAN (19.5), SINDH (15.2), PUNJAB (13.4), ISLAMABAD CAPITAL TERRITORY (10.4).

Rural gaps are highest in KHYBER PAKHTUNKHWA (30.8) and SINDH (21.9), and urban gaps are highest in KHYBER PAKHTUNKHWA (22.3) and BALOCHISTAN (20.0).

## Interpretation
Urbanization is associated with higher literacy for both men and women, while rural areas—especially for women—face steeper literacy shortfalls. Regional differences in gender gaps indicate that disparities are not uniform across rural and urban settings within each province/territory.

## Limitations
The notebook filters to MALE and FEMALE and excludes ALL SEXES, TRANSGENDER, and the top-level PAKISTAN rows during cleaning.

Literacy percentages in the analysis are computed from summed Literate and Population values across the four special age brackets rather than inspecting every age bracket separately or raw Literate % rows.

Descriptive comparisons show differences across groups but do not establish causal drivers on their own.

## Conclusion
Cleaning the multi-level Census-2023 spreadsheet into a tidy table (clean_data.xlsx) enabled clear comparisons of literacy rates and gender gaps across regions and rural/urban areas, supported by saved charts

## Team contribution statement
Areeba Abdullah Khan: coordination and final review

Laiba Wahab: data inspection and cleaning pipeline

Ammara Binte Tariq: descriptive tables and charts

Zeeshan Khan: documentation and presentation

All members reviewed the final report and can explain the analysis.
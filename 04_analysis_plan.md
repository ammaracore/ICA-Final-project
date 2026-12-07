# Analysis Plan

## Questions
1. What are the adult (>15) literacy rates for males and females in rural and urban areas of each province, and of Islamabad Capital Territory (ICT), in Census 2023?
2. How large is the urban-rural gap (urban Literate % minus rural Literate %, in percentage points) for males and for females in each province, and to what extent does that gap vary across provinces?
3. Is the urban-rural gap larger for females than for males, and does the size of this difference vary by province?

## Planned steps
1. Load the Excel file with pandas, skipping the title and header rows, and inspect its shape, columns, and data types.
2. Reshape the sheet into a long table by carrying the province, locality and sex labels down from the section-label rows.
3. Check missing values, duplicates, whether Literate % equals Literate ÷ Population × 100, and whether rural + urban, male + female + transgender, and the provincial-level units add up to their totals.
4. Select Literate % for Male and Female, Rural and Urban, for Khyber Pakhtunkhwa, Punjab, Sindh, Balochistan and ICT, with Pakistan as a national benchmark.
5. Calculate the gap (urban minus rural) in percentage points for males and for females in each province. Calculate the female gap minus the male gap. Add the urban ÷ rural ratio as a second measure, so that gaps starting from low literacy levels are read fairly.
6. Make charts to depict all the findings.
7. Explain what the charts show and state what they cannot establish.

## Interpretation rules
- Describe the data as Pakistan Census 2023, Table 13(b), adult (`>15`) literacy every time results are presented.
- Always show rural and urban levels beside the gap, and say whether a gap is in percentage points or a ratio.
- Do not claim that rural or urban residence, sex or province causes differences in literacy. The table cannot show causes.
- Treat ICT as a federal territory, not a province, and report it separately from the four provinces.
- Do not generalize beyond the areas in the file. Azad Jammu and Kashmir and Gilgit-Baltistan are not included.
- If a result appears surprising (for example, a negative gap), check the underlying rows before interpreting it.
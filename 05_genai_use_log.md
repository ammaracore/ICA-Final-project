# GenAI Use and Verification Log

## Team disclosure
We used a generative AI assistant to help with data cleaning and data analysis only. We did not use it to write the report text or to choose the project topic. We did not use AI-generated numbers as evidence: every figure in our report comes from the census file (`table_13b_national_1.xlsx`) or from our own notebook output.

## Example activity record

| Task | AI assistance | Human verification | Outcome |
|---|---|---|---|---|
| Data cleaning: reshape the sheet | Suggested carrying province, locality and sex labels down from the section-label rows to make a long table | Team compared the result with the original sheet and checked that it had 72 groups × 10 indicators = 720 rows | Accepted after test |
| Data cleaning: placeholder values | Suggested converting "-" to missing values | Data Lead checked that "-" appears only in the age-5 column and not in the `>18` column used for the analysis | Accepted after test |
| Data cleaning: pandas error | Suggested checking column labels (for example `>18` read as text, not a number) | Data Lead compared the suggestion with the actual column headers and tested the fix | Accepted after test |
| Data analysis: urban–rural gap | Suggested calculating gap = urban Literate % minus rural Literate %, and the female gap minus the male gap | Team recalculated several provinces by hand from the published Literate % and compared them with the notebook output | Accepted after test |

## Verification checklist
- [x] No personal or confidential information was entered.
- [x] AI-suggested code was read and tested by a team member.
- [x] Numerical claims were checked against the census file or notebook output.
- [x] Unsupported explanations were removed.
- [x] AI assistance is disclosed, and limited to data cleaning and data analysis.
- [x] Team members can explain the submitted work.

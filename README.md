# Los Angeles Crime Analysis (2020–2023)

**Status: in progress** – data loading and cleaning done; analysis and visualisations next.

## Business question
Where, when and to whom does crime happen in Los Angeles, and how has it changed since 2020?
The aim is to give a police department or city planner clear facts for deciding where to put patrols and prevention resources.

## Data
- **Source:** LAPD "Crime Data from 2020 to Present", City of Los Angeles Open Data portal (data.lacity.org)
- **Size:** 852,950 crime records, 27 columns
- **Period:** reports from 1 January 2020 to 4 December 2023
- **Main fields:** date reported and occurred, police area, crime type, victim age / sex / descent, premise, case status, latitude and longitude

The raw CSV is not included here because of its size. Download it from the portal and save it as
`Data for python course/Crime_Data_from_2020_to_Present.csv`.

## Tools
Python (Pandas, Matplotlib), Jupyter Notebook

## What I have done so far
1. Loaded the dataset and checked its structure, column types and size.
2. Checked missing values in every column.
3. Dropped 7 columns that were mostly empty or not needed for the analysis
   (weapon code and description, modus operandi, crime codes 2–4, cross street).
4. Converted the date columns from text to datetime.

## Data quality findings
| Column | Missing values | Share of records |
| --- | --- | --- |
| Cross street | 717,289 | 84% |
| Weapon used | 556,202 | 65% |
| Modus operandi | 118,311 | 14% |
| Victim sex / descent | ~112,600 | 13% |

- Victim age is recorded as **0** in many records, which most likely means "unknown" rather than a real age. These rows need to be excluded from any age analysis.
- Victim sex uses **X** for unknown in addition to empty values.

## Next steps
- [ ] Clean victim age (treat 0 as missing) and group victim sex unknowns
- [ ] Crime trend by month and year, 2020–2023
- [ ] Top 10 crime types and top 10 police areas
- [ ] Crime by hour of day and day of week
- [ ] Victim profile: age groups and sex
- [ ] Share of cases solved (arrests) by area
- [ ] Map of crime hotspots using latitude and longitude
- [ ] Summary of key findings and recommendations

# Human Resources Project

I take one HR workbook, clean it, and answer the questions it asks about headcount, pay, performance and tenure. The notebook is the whole project: it loads five tables, fixes what is wrong with them, and works through each question with a chart and a short answer.

## About the data

`HR_Dataset_Unclean.xlsx` holds five sheets:

- `DimEmployee`: 605 rows covering 600 employees. 5 rows are exact duplicates.
- `DimDepartment`, `DimJobTitle`, `DimCity`: small lookup tables.
- `FactEmployeePerformance`: 7,200 rows, one per employee per month, for the 12 months of 2024.

**The data is generated practice data.** It was built to look like an HR system, not collected from a real company. The columns were drawn independently of each other, so relationships between them come out at zero. I say so in the notebook wherever it changes the answer, and most of the interesting questions here end in "no difference".

The grain is the thing to know. The fact table is monthly, so counting its rows counts employee-months, not people. 7,200 rows is 600 employees, not 7,200 employees. Every count of people in this project comes from the employee table, and every monthly measure comes from the fact table.

## Tools

Python with pandas and numpy for the data work, matplotlib and seaborn for the charts, scipy for the statistical tests, openpyxl to read the workbook, Jupyter to run the notebook.

## What I found

1. **The gender split is even.** 304 men and 296 women, or 50.7 to 49.3 percent. Each department is close to even too, and a chi-square test finds no link between department and gender (p = 0.57).
2. **Departments and cities perform the same.** Average performance is 3.02 out of 5. IT leads at 3.09 and Operations trails at 2.95. That 0.14 gap sits against a standard deviation of about 1.4, and an ANOVA gives p = 0.38, so the departments are indistinguishable. By city the range is 3.08 in Zagazig down to 2.95 in Alexandria, with p = 0.77.
3. **Pay is flat and does not follow the job titles.** Average monthly salary is 9,514. Every department falls between 9,409 and 9,607, a 2 percent spread, while the spread inside a single department is about 3,200. `DimJobTitle` lists salary bands such as HR Specialist at 5,000 to 7,000, but every title actually averages between 9,400 and 9,600. Salary was generated independently of everything else in the file.
4. **Performance is not related to bonus, attendance or overtime.** Performance against bonus is r = 0.0004, against attendance r = 0.013, against overtime r = 0.025. Overtime is the only one with a small p value, and r = 0.025 means overtime explains about 0.06 percent of the variation in performance. There is no signal to report.
5. **Average tenure is 4.73 years.** Measured from 2024-12-31, the end of the data, so the number is the same on every run. HR is highest at 5.05 years and Sales lowest at 4.48, so departments are within about half a year of each other.

## Data problems I fixed

- 5 duplicate employee rows. They had been inflating the joined table to 7,260 rows.
- 15 missing names and 29 missing ages. I filled ages with the median computed in the notebook, not a typed number.
- 20 monthly salary rows at zero or below, down to -4,838. I treat them as missing.
- 48 employees with a hire date in 2025 who also have 2024 monthly records. Both cannot be true, so I leave them out of tenure.
- A `RecordID` column that repeats 118 times, so it is not a key. I key on (EmployeeID, Month), which is unique.

## How to run it

```
pip install -r requirements.txt
jupyter notebook Human_Resources.ipynb
```

Run the cells from top to bottom. The notebook reads `HR_Dataset_Unclean.xlsx` from the same folder.

# Student Placement Risk Prediction

Identify students who may need **additional training before campus placements**, using simple Python, Google Colab and Power BI.

## Problem Statement

Colleges want to identify students who may need extra training before campus placements. This project scores every student from their academic and skill data and sorts them into **Low, Medium and High risk** groups, so the training team knows who to support first.

## Features

- Takes 5 inputs per student: **CGPA, Internships, Technical Skills, SSLC, HSC**
- Validates every input with Pydantic
- Calculates a placement readiness score out of 100
- Classifies students into **High / Medium / Low risk**
- Exports an Excel file with one sheet per risk category
- Live dashboard and live single-student prediction inside Google Colab
- Connects to Power BI for a visual dashboard

## Tech Stack

| Tool | Use |
|---|---|
| Python | Main language |
| NumPy | Scoring and risk categories |
| Pandas | Data table and Excel export |
| JSON | Student input data |
| Pydantic | Input validation |
| Google Colab | Run the code and live demo |
| Power BI | Dashboard |

Optional (live API option): Flask, pyngrok

## Workflow

```mermaid
flowchart LR
    A[Student data JSON] --> B[Pydantic validation]
    B --> C[Pandas table]
    C --> D[Score out of 100]
    D --> E[Risk category]
    E --> F[Excel / CSV output]
    F --> G[Power BI dashboard]
```

## How the Score Works

Each input is divided by its maximum value and multiplied by its weight:

| Input | Maximum | Weight |
|---|---|---|
| CGPA | 10 | 35 |
| Internships | 3 | 20 |
| Technical Skills | 10 | 25 |
| SSLC | 100 | 10 |
| HSC | 100 | 10 |

The weights add up to 100, so the final score is out of 100. The weights and cutoffs are starting values and can be changed to suit your college.

| Score | Risk level | Meaning |
|---|---|---|
| Below 50 | High risk | Needs extra training |
| 50 to 69 | Medium risk | Needs some support |
| 70 and above | Low risk | Placement ready |

## Project Files

```
.
├── placement_simple.py       # Main code: load, score, classify, export Excel
├── placement_live_demo.py    # Colab live dashboard and single-student form
├── placement_api.py          # Optional: serve results to Power BI with Flask + ngrok
└── README.md
```

## How to Run (Google Colab)

1. Open Google Colab and create a new notebook (or open the shared notebook: `YOUR_COLAB_LINK`).
2. Paste the code from `placement_simple.py` and run it.
3. The code creates 200 demo students, calculates scores and risk, and downloads `placement_result.xlsx`.
4. For the live demo, add the two cells from `placement_live_demo.py` after the main code.

To use your own data, delete STEP 2 in the code and upload a `students.json` file in this format:

```json
[
  {"name": "Arun", "cgpa": 8.7, "internships": 2, "technical_skills": 7, "sslc": 90, "hsc": 88}
]
```

## Output

`placement_result.xlsx` has 4 sheets:

| Sheet | Contents |
|---|---|
| All students | Every student with score and risk |
| High risk | Students who need extra training |
| Medium risk | Students who need some support |
| Low risk | Placement-ready students |

## Connect to Power BI

1. Open Power BI Desktop and go to **Get Data → Excel workbook** (or **Text/CSV**).
2. Select `placement_result.xlsx` and load the **All students** sheet.
3. Add visuals using the `risk` column:
   - Donut chart of students by risk
   - Slicer for `risk`
   - Table of High risk students
   - Cards for total students and average score

For an online link instead of a downloaded file, see `placement_api.py` (Flask + ngrok).

## Important Notes

- The data in this repository is **randomly generated demo data**, not real students.
- Do not upload real student data to a public repository.
- Never put API tokens (such as an ngrok token) in the code. Use Colab Secrets.

## Future Improvements

- Train a machine learning model (for example Logistic Regression or Random Forest) on real historical placement data
- Add more inputs such as certifications, projects and communication skills
- Recommend specific training areas for each student

## Author

Kamali, B.Tech Artificial Intelligence and Data Science

# Heart Disease Analysis

A small Flask website that presents a heart disease data analysis built in Tableau.
It has interactive dashboards on demographics, lifestyle risk factors and medical
conditions, plus a guided story that walks through the findings.

## Pages

| Route | What it shows |
|---|---|
| `/` | Project overview and links to each dashboard |
| `/dashboard` | The three dashboards, embedded from Tableau Public |
| `/story` | A Tableau story that summarises the analysis |

The dashboards are hosted on Tableau Public:

- [Demographic analysis](https://public.tableau.com/views/heartdiseaseg/Demographicanalysis)
- [Lifestyle risk factors](https://public.tableau.com/views/heartdiseasegro/LifestyleRiskFactors)
- [Medical conditions](https://public.tableau.com/views/heartdiseasegr/MedicalConditionsAnalysis)
- [Analysis story](https://public.tableau.com/views/heartdiseasegroupsss/HeartDiseaseAnalysisStory)

## Tech stack

Python, Flask, Gunicorn, HTML/CSS and Tableau Public.

## Run locally

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python app.py
```

Then open http://localhost:5000.

## Deploy (Render)

- Build command: `pip install -r requirements.txt`
- Start command: `gunicorn app:app`

The app reads the `PORT` environment variable, which Render sets automatically.

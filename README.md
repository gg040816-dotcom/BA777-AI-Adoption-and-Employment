# AI Adoption and Employment (2023–2025)

A team project for BA777 at Boston University (Questrom M.S. in Business Analytics).

## Question
Since generative AI tools like ChatGPT came out, many job seekers worry that AI will take their jobs. We asked: is AI replacing workers, or helping them? And how does a job's AI exposure relate to its wages, job openings and layoffs?

## Data
Seven public datasets from 2023 to 2025, cleaned into 15 tables in BigQuery:
- BLS Occupational Employment and Wage Statistics (OEWS)
- BLS Job Openings and Labor Turnover Survey (JOLTS)
- AI exposure scores (Felten, Raj and Seamans)
- Layoffs.fyi
- S&P 500 stock prices
- Federal funds rate (FRED)
- SEC annual reports (10-K)

## Approach
- Cleaned all datasets in BigQuery using SQL
- Designed an ERD with 6 bridge tables to link datasets that don't share a common key
- Analyzed three areas: jobs and wages, hiring and layoffs, and companies and markets
- Built an interactive dashboard in Data Studio and published it on a website

## Key Findings
- Employment grew in all three AI exposure groups. The Moderate group grew the most (+2.59%).
- Job openings fell in all 16 industries, but high AI exposure industries fell the least (-18% vs. -34% for Low).
- Monthly layoffs and job openings moved together (r = 0.83), mostly because both fell over time.
- These results show associations, not causation.

## My Contributions
- Cleaned the JOLTS job openings and Layoffs.fyi data in BigQuery (filtering, deduplication, before-and-after checks)
- Built the JOLTS–NAICS crosswalk table to link job openings with industry AI exposure scores, and checked that every industry matched with no double counting
- Wrote and analyzed the hiring and layoffs questions (Part B), and drafted an early version of the companies and markets questions (Part C)
- Built the Part B dashboard page in Data Studio, including summary tables in BigQuery and a filter that updates multiple charts
- Drafted the presentation storyboard and presented the introduction and data overview

## Tools
SQL (BigQuery), Google Colab, Data Studio (Looker Studio), Vercel

## Links
- Notebook: [A06_Relationship_Between_AI_Adoption_and_Employment.ipynb](A06_Relationship_Between_AI_Adoption_and_Employment.ipynb)
- Website and dashboard: [ba777-a06-ai-employment.vercel.app](https://ba777-a06-ai-employment.vercel.app/)

## Team
Sophia Lee, Jingyu Zhang, Shihan (Sienna) Huang, Muntira (View) Samalapa, Tobey Fung

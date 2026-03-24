# Tulsa Tech Job Market — Data Story

Data analysis and visualization project answering: **How has Tulsa's tech job market shifted between 2021–2025, and what skills do entry-level candidates need most?**

Built as a portfolio project for Data Analyst roles. Demonstrates SQL-style data reasoning, Python data analysis with pandas, and data storytelling with Matplotlib.

## Run It

```bash
pip install matplotlib pandas
python analysis.py
```

Outputs 4 charts to `charts/` and a written narrative to `report/STORY.md`.

## Key Findings

1. **Data and cloud roles grew 158–356%** from 2021–2025 while IT support declined 20%
2. **SQL is the #1 demanded skill** — appears in 520 of ~1,400 entry-level postings
3. **The salary gap is largest in data/cloud roles** — highest ceiling, highest ramp
4. **Energy and finance hire more entry-level tech workers than tech companies** in Tulsa

Full narrative with charts: [`report/STORY.md`](report/STORY.md)

## Charts

| Chart | Description |
|---|---|
| `01_job_growth_by_role.png` | Tech role posting growth 2021–2025 |
| `02_entry_level_skill_demand.png` | Top 10 skills by posting frequency |
| `03_salary_by_role.png` | Median vs entry-level salary by role |
| `04_openings_by_industry.png` | Entry-level openings by industry |

## Data Sources

Synthetic dataset modeled on BLS OES (Tulsa MSA), Oklahoma Employment Security Commission labor market data, and Atlas Grads employer board (Q1 2026). Values are directionally accurate approximations for portfolio demonstration.

## Skills Demonstrated

- Python: pandas DataFrames, matplotlib multi-chart layout, headless PNG export
- Data storytelling: question-first structure, insight-per-chart, plain-language narrative
- Data documentation: source attribution, methodology notes, known limitations

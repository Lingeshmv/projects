# Build this in Power BI

The dashboard in this project runs in a browser. It wasn't made in Power BI. The clean data is ready for it, so these are the steps to build a Power BI version. I haven't built it yet. Power BI Desktop needs Windows.

1. In Power BI Desktop choose **Get data**, then **Text/CSV**. Load `projects.csv`, `changes.csv` and `red_reasons.csv` from `data/clean`.
2. In **Model view** join `changes[project_id]` to `projects[project_id]` and `changes[project_id]` to `red_reasons[project_id]`. Both are one to many, starting from `changes`.
3. Choose **View**, **Themes**, **Browse for themes** and pick `theme.json`.
4. Add the measures from `measures.dax`.
5. Build the page:

| Visual | Fields | What it should show |
|---|---|---|
| Cards | Projects now, Red now, Red share now, Usual delay in months | 189, 34, 18% and 17 |
| 100% stacked bar | `projects[year]`, `projects[rating]`, count | 31 red last year, 34 now |
| Matrix | `changes[rating_2025]` by `changes[rating_2026]`, count | 14 went from amber to red |
| Bar chart | `red_reasons[reason]`, count | 16 are redoing their plan |
| Slicers | `changes[department]`, `changes[category]` | Filters the whole page |

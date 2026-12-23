# UK government project rescue

What changed in the UK government's major projects in one year, why 34 of them are red and what I'd do next. It's written the way I'd explain it to a client.

**[Open the dashboard](https://lingeshmv.github.io/projects/real-project-rescue.html)** · [See the Python](clean_and_compare.ipynb) · [Download the Excel file](real-project-rescue.xlsx)

![Ratings in March 2025 and March 2026](pictures/1-before-and-now.png)

## Step 1: get the data

I used the government's official files for two years. There were 213 projects in March 2025 and 189 in March 2026. Each one has a health rating: green, amber or red.

Sources: [NISTA Annual Report 2024-25](https://www.gov.uk/government/publications/nista-annual-report-2024-2025) and [NISTA Major Projects Annual Report 2025-26](https://www.gov.uk/government/publications/nista-major-projects-annual-report-2025-26)

## Step 2: clean it in Python

| Problem | What I did |
|---|---|
| The rating was split over two columns | Joined them into one |
| Sentences in place of costs, dates and ratings | Marked them as not published |
| Some end dates were a range | Used the middle date |
| Names in capitals, stray spaces and different department codes | Made them the same in both years |
| Budget difference had no plus or minus sign | Worked it out again from the two amounts |

My totals match the published reports for both years. The notebook stops if they don't.

## Step 3: compare last year with now

![Where last year's projects ended up](pictures/2-what-changed.png)

- There are 24 fewer projects but 3 more red ones
- 16 of last year's 31 red projects are still red
- 14 went from amber to red and 18 went from amber to green
- 60 projects have a later end date, usually by about 17 months

## Step 4: find out why

![Reasons why projects are red](pictures/3-why-they-are-red.png)

The files don't give a reason, so the written notes for all 34 red projects were read and grouped. 25 of them are redoing their plan, waiting for a decision or both.

## Step 5: test a warning sign

![Testing a warning sign](pictures/4-warning-sign-test.png)

I checked if low spending last year could have warned us. It looked strong at first but it didn't hold up when I changed the cut-off. I kept it in because knowing what doesn't work is useful too.

## Step 6: my recommendation

![My 30-day plan](pictures/5-what-i-would-do.png)

I picked three projects with a clear cause and wrote a 30-day plan for them. It also says what I'd need the client to decide.

This is what I'd recommend from the published information. I haven't worked on these projects.

## What's in this folder

| File | What it is |
|---|---|
| `clean_and_compare.ipynb` | The Python: cleaning, checks, comparison and charts |
| `dashboard.html` | The interactive dashboard. Download it and open it in any browser |
| `real-project-rescue.xlsx` | The comparison, the rescue plan and every project |
| `data/original` | The two government files, unchanged |
| `data/clean` | The clean data |
| `power-bi` | Steps, measures and colours for building this in Power BI |
| `project.json` | A summary for anyone who wants to use it in code |

To run it yourself, install what's in `requirements.txt` and open the notebook from this folder.

Contains public sector information licensed under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/).

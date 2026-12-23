# UK government project rescue

The UK government gives each of its major projects a health rating: green, amber or red. I wanted to know why projects turn red and what I'd do about it.

[See the project page](https://lingeshmv.github.io/projects/real-project-rescue.html) · [Download the Excel file](real-project-rescue.xlsx)

![34 of 189 projects are red](pictures/1-project-health.png)

## Step 1: get the data

I used the official data file for 2025-26, which has 189 projects. The ratings are from the end of March 2026.

Source: [NISTA Major Projects Annual Report 2025-26](https://www.gov.uk/government/publications/nista-major-projects-annual-report-2025-26) on gov.uk

## Step 2: check it

My totals match the published report: 34 red, 109 amber, 29 green and 17 with no published rating.

I also compared the end dates in the table with the dates in the written notes. For six red projects they don't match.

![Six projects with two different end dates](pictures/6-report-check.png)

## Step 3: find out why projects are red

The data has no column for the reason, so the notes for all 34 red projects were read and grouped. A project can have more than one reason.

![Reasons why projects are red](pictures/2-why-they-are-stuck.png)

- 16 are redoing their plan
- 13 are waiting for a decision
- 11 don't have their money settled

There was a warning sign in the budgets too. 59% of red projects expected to spend at least 10% less than planned in the year. For green projects it's 29%.

![Red projects are more likely to underspend](pictures/3-warning-sign.png)

## Step 4: choose where to start

I picked three projects with a clear cause that a project manager can act on straight away.

![The three projects I'd call first](pictures/4-three-first-calls.png)

## Step 5: my solution

A 30-day rescue plan. Week 1, get the facts. Week 2, fix the plan. Week 3, get the decision. Week 4, report one date that everyone agrees on.

![My 30-day rescue plan](pictures/5-rescue-plan.png)

This is what I'd recommend from the published information. I haven't worked on these projects.

## What's in this folder

| File | What it is |
|---|---|
| `real-project-rescue.xlsx` | Summary, rescue plan, all 34 red projects, date errors and source notes |
| `project.json` | The same data for anyone who wants to use it in code |
| `project-page.html` | The full project page. Download it and open it in your browser |
| `pictures` | The charts and tables shown above |

Contains public sector information licensed under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/).

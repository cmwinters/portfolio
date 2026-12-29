# GitHub Projects: bringing planning back to GitHub

Developers wrote code on GitHub but planned their work somewhere else. We built a planning tool to win that work back.

| At a glance |  |
| --- | --- |
| Status | Active |
| Years | 2019–2023 |
| Role | One of three product designers, and the only one there from inception to launch |
| Launched | July 2022 |
| Open escalations at Grafana Labs | 20 → 4 |
| Patterns adopted by GitHub’s design system | 2 |

## Key decisions

**Custom fields belong in the table.** I made adding a field feel like adding a spreadsheet column, with no trip to a settings page.

*Image: prototype, mockup and shipped version (slides 22, 23 and 48).*

**Simple automations beat a workflow builder.** Prebuilt automations let us ship sooner. Building on another designer’s first pass, I wrote each one to read as a sentence, then added customizable automations.

*Image: the auto-add automation (slide 45).*

**Templates give teams a head start.** Teams asked for best practices, so we added ready-made templates and let them create their own.

*Image: the template picker (slide 29).*

## Impact

> “We’ve been using it with a small team of developers for a few months and it is amazing. It matches exactly with my mental model of project management.”
>
> [nicolaslem on Hacker News](https://news.ycombinator.com/item?id=30839934), March 2022, on the beta

- **Grafana Labs:** One team went from an average of 20 open escalations to 4 [after moving to Projects and GitHub Actions](https://github.blog/engineering/engineering-principles/how-the-grafana-alerting-team-scales-their-issue-management-with-github-projects/).
- **Shopify:** A program manager [praised custom fields and bulk adding](https://www.youtube.com/watch?v=vqbcNXtHgvg) at GitHub Universe 2022.
- **GitHub:** Our side sheet and filter became part of the company’s design system.

<details>
<summary>Sources</summary>

- **Launched July 2022:** [GitHub Blog](https://github.blog/news-insights/product-news/planning-next-to-your-code-github-projects-is-now-generally-available/), July 27, 2022.
- **20 → 4 open escalations:** [GitHub Blog](https://github.blog/engineering/engineering-principles/how-the-grafana-alerting-team-scales-their-issue-management-with-github-projects/), March 15, 2023. The average for Grafana’s Alerting team before the move, compared with the last quarter of 2022. The team credits its automation, which also used GitHub Actions.
- **2 patterns adopted by the design system:** The side sheet and the filter, from my time on the team. The side sheet is documented in [Primer](https://primer.style/product/components/dialog/), GitHub’s design system.

</details>

## Gallery: a closer look at the craft

| Group | Slide | Caption |
| --- | --- | --- |
| Adding work | 32 | Add many issues at once without leaving the project. This side sheet later became part of the design system. |
| Adding work | 34 | Developers live in repositories, so they can add issues to a project from there too. |
| Adding work | 40 | Paste an issue’s link and it joins the project. |
| Custom fields | 24 | Four ways to handle a cell with more labels than it can show. |
| Custom fields | 54 | Type an option that doesn’t exist yet and create it on the spot. |
| Custom fields | 50 | Colors and descriptions for each option, using a color picker from the Issues team. |
| Shaping the view | 59 | Grouped rows work like a kanban board turned on its side. |
| Shaping the view | 61 | Sort, filter or group from the column itself. People did better with several ways to start. |
| Shaping the view | 64 | Early users wanted to exclude items, not just find them. This filter later shaped the design system’s own. |
| Staying in context | 85 | Read and comment on an issue without leaving the project, a top request from users. |

# GitHub Projects: bringing planning back to GitHub

| At a glance |  |
| --- | --- |
| Status | Active |
| Years | 2019–2023 |
| Role | Product designer, inception to launch |
| Launched | July 2022 |
| Open escalations at Grafana Labs | 20 → 4 |
| Patterns adopted by GitHub’s design system | 2 |

**Problem:** Developers wrote code on GitHub but planned their work somewhere else.

**My role:** One of three product designers, and the only one on the project from its inception through general availability in July 2022. I worked with a cross-functional team of product managers and engineers.

**Result:** A new planning tool built into GitHub, used by teams at companies like Shopify. Several of its patterns became part of GitHub’s design system.

**In the wild:** After moving to Projects and GitHub Actions, one Grafana Labs team went from an average of 20 open escalations to 4 ([source](https://github.blog/engineering/engineering-principles/how-the-grafana-alerting-team-scales-their-issue-management-with-github-projects/)).

*Image idea: the grouped table from slide 59.*

## The problem

GitHub Issues was good at capturing work and bad at organizing it. Teams coped by inventing elaborate label systems, or they left for another tool.

We set out to win that work back.

## How I worked

I designed flows before screens. With our PM, I turned big bets into user stories, then sketched each one as a low-fidelity clickable prototype. I brought the team several options and a recommendation, and stayed with engineering through build to close gaps and review pull requests.

*Image idea: custom field creation in three steps, from gray prototype (slide 22) to detailed mockup (23) to shipped (48).*

## Three decisions that shaped the product

### Custom fields belong in the table

Teams needed their own metadata, but a trip to a settings page would have made every field feel like a commitment. I treated creating a field like adding a spreadsheet column, with setup in a small popover right there. Later, people could also add a new option by typing it into a cell.

*Image idea: adding the option “Research” from inside a cell (slide 54), cropped close.*

### Simple automations beat a workflow builder

Customers wanted issues to flow into projects automatically. A full workflow builder would have taken a large engineering investment and delayed everything else. We shipped a set of prebuilt automations instead. Building on another designer’s first pass, I wrote each automation to read as a sentence, so people could tell what it did before turning it on.

The trade-off was flexibility: you couldn’t add your own steps. I later designed support for customizable automations, including the most requested one: automatically adding issues that match a filter you write.

*Image idea: the auto-add automation (slide 45), cropped so its two steps read as one sentence.*

### Templates gave teams a head start

As more teams adopted Projects, many asked for best practices and a place to start. We added templates, including defaults made by GitHub, and let teams turn their own projects into templates. Starting from scratch stayed one click away.

*Image idea: the template picker (slide 29), which shows templates and blank layouts side by side.*

## Impact

> “We’ve been using it with a small team of developers for a few months and it is amazing. It matches exactly with my mental model of project management.”
>
> [nicolaslem on Hacker News](https://news.ycombinator.com/item?id=30839934), March 2022, on the beta

**Teams moved their planning to GitHub.** Grafana’s Alerting team made Projects its only planning tool, with separate views for backend, front-end, UX and docs. SamagraX replaced Google Sheets for gathering requirements, [piloting with two programs before all of them adopted it](https://samagragovernance.in/blog/2023-09-06-sprinting-with-github/).

**Customers valued the bets we made.** At [GitHub Universe 2022](https://www.youtube.com/watch?v=vqbcNXtHgvg), Shopify’s Lisa Vanderschuit praised custom fields, list views and bulk adding, and said the new Projects was worth switching to.

**A better design system.** Our side sheet for adding issues in bulk became a variant of the system’s dialog. Our filter, with autocomplete, was improved by the design systems team and added to the system. We also tested their early components in a real product and sent back what we learned.

<details>
<summary>Sources</summary>

- **Launched July 2022:** [GitHub Blog](https://github.blog/news-insights/product-news/planning-next-to-your-code-github-projects-is-now-generally-available/), July 27, 2022.
- **20 → 4 open escalations:** [GitHub Blog](https://github.blog/engineering/engineering-principles/how-the-grafana-alerting-team-scales-their-issue-management-with-github-projects/), March 15, 2023. The average for Grafana’s Alerting team before the move, compared with the last quarter of 2022. The team credits its automation, which also used GitHub Actions.
- **2 patterns adopted by the design system:** The side sheet and the filter, from my time on the team. The side sheet is documented in [Primer](https://primer.style/product/components/dialog/), GitHub’s design system.
- **Two pilot programs at SamagraX:** [Samagra blog](https://samagragovernance.in/blog/2023-09-06-sprinting-with-github/), September 6, 2023.

</details>

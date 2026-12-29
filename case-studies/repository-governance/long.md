# Repository Governance: secure by default, across thousands of repositories

| At a glance |  |
| --- | --- |
| Status | Active |
| Years | 2023–2025 |
| Role | Owned design of Custom Properties; co-owned design of the ruleset creation form |

**Problem:** Companies with thousands of repositories had to protect them one at a time.

**My role:** Owned design of Custom Properties, joining after early working versions existed. I also co-owned the design of the ruleset creation form, focusing on branch and tag rules.

**Result:** Admins can write a rule once, apply it everywhere it belongs, and have new repositories start out compliant.

- **Over 1 in 5** open source repositories using rules (2023) *Image idea: still image of that slide from Universe 2023*
- **3,000** repositories covered at Swissquote
- **Under 45 days** for GitHub to give every active repository an owner

**In the wild:** Swissquote [defined its code review rules once](https://medium.com/swissquote-engineering/github-rulesets-because-two-reviewers-are-better-than-a-hotfix-9f03124f1110) and targeted 3,000 repositories, using custom properties to decide which rules applied.

*Image idea: filtering repositories by the property “environment: production” (slide 127).*

## The problem

GitHub’s branch protections worked, but only for a single repository. An organization with 100 repositories and a few rules each had hundreds of settings to create by hand, with no way to keep them in sync. Many large customers had built their own tools to cope.

We shipped two features that work together. **Custom properties** describe a repository, such as whether it runs in production. **Rulesets** use those descriptions to decide which repositories a rule covers.

*Image idea: side by side of rules and custom properties*

## How I worked

I helped bring design thinking to an engineering-led team. We were working within settings pages people already relied on, so I built on existing design system components instead of redesigning the pages around them.

Two improvements I made to Custom Properties:

- **Clearer defaults.** It wasn’t obvious when a repository was inheriting a default value. I redesigned how defaults were displayed, so admins could tell what was inherited.
- **Focused bulk editing.** I separated the list of properties from the flow for editing their values, so each task had its own place.

## Three decisions that shaped the product

### Make new repositories compliant from the start

Fixing existing repositories wasn’t enough, because teams create new ones all the time. Admins can mark a property as required and give it a default value. Every new repository gets that property when it’s created, and any ruleset that targets it applies right away.

*Image idea: required properties on the new repository page (slide 140).*

### Design for people who live in the API

Most customers preferred to make bulk changes through the API, so the interface follows the same steps: choose repositories, then set their properties.

Most rulesets were created through the API too. People came to the form when something wasn’t working. We kept the whole ruleset on one page with few nested boxes, so an admin could scan it and find the problem.

*Image idea: the full ruleset form (slide 125).*

### Put rules where people already work

Most developers never see a ruleset. They see its effect. I used the visual language of each page, so a blocked merge looks like part of the pull request. When a branch is protected, the option to commit straight to it is gone.

*Image idea: the blocked merge (slide 132) beside the commit dialog (slide 134).*

## Impact

> “Compared to repository topics, properties seem much more powerful as filtering mechanism. It’s so much more transparent (from a user perspective) what repositories are assigned to which resources than what we have now.”
>
> [reiniertimmer on GitHub Community](https://github.com/orgs/community/discussions/69914#discussioncomment-7383988), October 2023, on Custom Properties

**Wide adoption.** By November 2023, about four months after launch, [GitHub reported](https://www.youtube.com/watch?v=h_o9kFPVeiw&t=1385s) that more than 1 in 5 open source repositories were using repository rules.

**Trusted for compliance.** Twilio and Thomson Reuters both [credited repository rules](https://github.blog/news-insights/product-news/github-repository-rules-are-now-generally-available/) with helping them enforce security and compliance policies.

**A foundation for other teams.** By 2025, other GitHub teams had extended rulesets to [control who can edit AI agents](https://www.youtube.com/watch?v=7YEi5SoVzNQ&t=1928s) and to [enforce code quality](https://www.youtube.com/watch?v=Ptach9Ouzj8&t=879s).

**Still paying off at GitHub.** In 2026, after I’d left, GitHub’s security team [built on custom properties](https://blog.github.com/security/application-security/how-github-gave-every-repository-a-durable-owner/) to give every active repository a validated owner in under 45 days. Before that, fewer than half of its more than 14,000 repositories had a clear owner.

<details>
<summary>Sources</summary>

- **More than 1 in 5 open source repositories:** [GitHub Universe 2023, day 2 keynote](https://www.youtube.com/watch?v=h_o9kFPVeiw&t=1385s), at 23:05. The talk doesn’t explain how GitHub counted. Rules [launched on July 24, 2023](https://github.blog/news-insights/product-news/github-repository-rules-are-now-generally-available/).
- **3,000 repositories at Swissquote:** [Swissquote Tech Blog](https://medium.com/swissquote-engineering/github-rulesets-because-two-reviewers-are-better-than-a-hotfix-9f03124f1110), November 20, 2025.
- **Under 45 days, more than 14,000 repositories, fewer than half with a clear owner:** [GitHub Blog](https://blog.github.com/security/application-security/how-github-gave-every-repository-a-durable-owner/), July 9, 2026. About 3,000 repositories stayed active and the rest were archived.

</details>

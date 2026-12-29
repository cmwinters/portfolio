# Repository Governance: secure by default, across thousands of repositories

Companies with thousands of repositories had to protect them one at a time. We gave admins a way to write a rule once and apply it everywhere it belongs.

| At a glance |  |
| --- | --- |
| Status | Active |
| Years | 2023–2025 |
| Role | Owned design of Custom Properties; co-owned design of the ruleset creation form |

- **Over 1 in 5** open source repositories using rules (2023)
- **3,000** repositories covered at Swissquote
- **Under 45 days** for GitHub to give every active repository an owner

## Key decisions

**New repositories are born compliant.** Admins can require a property for new repositories and set a default, so the right rules govern the repository from the moment it is created.

*Deck: [Configuring repository governance](flow-decks.md#deck-1-configuring-repository-governance).*

**Rules appear where developers already work.** A blocked merge looks like part of the pull request, and the option to commit to a protected branch is simply gone.

*Deck: [Rules in context](flow-decks.md#deck-2-rules-in-context).*

**Complex policies are easy to understand.** People often opened the form to find out why something wasn’t working. We kept the whole ruleset on one page, so they could scan it and spot the problem.

*Deck: [Managing rulesets](flow-decks.md#deck-3-managing-rulesets).*

**The interface follows the API.** Most customers made bulk changes through the API, so I designed bulk editing around the same steps: choose repositories, then set their properties.

*Image: setting properties on 10 repositories (slide 115).*

## Impact

> “Compared to repository topics, properties seem much more powerful as filtering mechanism. It’s so much more transparent (from a user perspective) what repositories are assigned to which resources than what we have now.”
>
> [reiniertimmer on GitHub Community](https://github.com/orgs/community/discussions/69914#discussioncomment-7383988), October 2023, on Custom Properties

- **Twilio and Thomson Reuters** [credited repository rules](https://github.blog/news-insights/product-news/github-repository-rules-are-now-generally-available/) with helping them enforce security and compliance policies.
- **Swissquote** [defined its code review rules once](https://medium.com/swissquote-engineering/github-rulesets-because-two-reviewers-are-better-than-a-hotfix-9f03124f1110), using custom properties to decide where they apply.
- **GitHub’s security team** [built on custom properties](https://blog.github.com/security/application-security/how-github-gave-every-repository-a-durable-owner/) in 2026, after I’d left, to give every active repository an owner.

<details>
<summary>Sources</summary>

- **Over 1 in 5 open source repositories:** [GitHub Universe 2023, day 2 keynote](https://www.youtube.com/watch?v=h_o9kFPVeiw&t=1385s), at 23:05. The talk doesn’t explain how GitHub counted.
- **3,000 repositories at Swissquote:** [Swissquote Tech Blog](https://medium.com/swissquote-engineering/github-rulesets-because-two-reviewers-are-better-than-a-hotfix-9f03124f1110), November 20, 2025.
- **Under 45 days:** [GitHub Blog](https://blog.github.com/security/application-security/how-github-gave-every-repository-a-durable-owner/), July 9, 2026. About 3,000 repositories stayed active and the rest were archived.

</details>

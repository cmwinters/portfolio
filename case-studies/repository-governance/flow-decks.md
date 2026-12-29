# Repository Governance: flow decks

Three short decks to sit under the Repository Governance case study. Each follows one flow, with one idea per slide. The screens share a made-up company, Axionary, which ties the decks together. They follow the order of the key decisions in the short version.

“Image” is the slide number in the Figma deck.

## A template for any flow deck

The decks below follow this pattern, and you can reuse it for other projects.

| Slide | Job | How to write it |
| --- | --- | --- |
| 1 | The promise | What the flow makes possible, in under ten words. Show the finished screen. |
| 2 | The problem | What people had to do before. Text only is fine. |
| 3 to 6 | The flow | One step per slide. The headline says what the person can now do, not what the feature is called. |
| 7 | The detail | One small decision you’re proud of, with the reason. |
| 8 | The outcome | What changed, where it spread, or a number with a source. Skip it if you don’t have one. |

Keep headlines to one line and supporting text to one sentence.

## Deck 1: Configuring repository governance

*Shown on the page:* How Custom Properties let admins set things up once, so new repositories are born compliant.

| # | Headline | Supporting line | Image |
| --- | --- | --- | --- |
| 1 | Describe a repository once, then act on it anywhere |  | 107, cropped to the properties panel |
| 2 | Admins had no built-in way to sort thousands of repositories | They needed their own categories, such as environment or data sensitivity. | Text only |
| 3 | Create a property once for the whole company | Every organization in the enterprise inherits it. | 112 |
| 4 | Make it required, with a default | New repositories never start out blank. | 113 |
| 5 | Two jobs, two places | I separated the list of properties from the flow for setting their values. | 114 |
| 6 | Update many repositories at once | Choose repositories, then set their properties. These are the same steps admins follow in the API. | 115 |
| 7 | See what’s inherited | Default values are labeled, so admins can tell them apart from values someone chose. | 120 |
| 8 | Change your mind safely | Undo an edit, or go back to the default. | 122 |
| 9 | New repositories are born compliant | Required properties are set when a repository is created, so the right rules apply right away. | 140 |

## Deck 2: Rules in context

*Shown on the page:* What developers see when a rule applies to them.

| # | Headline | Supporting line | Image |
| --- | --- | --- | --- |
| 1 | Good governance feels like part of the product |  | 132 |
| 2 | A blocked merge looks like the rest of the pull request | We checked the approach with the pull requests team. | 132 |
| 3 | Can’t commit to a protected branch? We don’t offer it | The option is gone, with a short reason in its place. | 134 |
| 4 | Over 1 in 5 open source repositories were using rules by November 2023 | [GitHub Universe 2023](https://www.youtube.com/watch?v=h_o9kFPVeiw&t=1385s) | Still from the talk |

## Deck 3: Managing rulesets

*Shown on the page:* From protecting one repository at a time to one rule for all of them.

| # | Headline | Supporting line | Image |
| --- | --- | --- | --- |
| 1 | One rule, everywhere it belongs |  | 125 |
| 2 | Automated checks had a loophole | They only guard pull requests. Commit straight to a branch, and you skip them. | 105 |
| 3 | Branch protections closed it for one repository | An organization with hundreds of repositories had to repeat the work in each. | 106 |
| 4 | Try a rule before you enforce it | Run it in evaluate mode first to see what it would block. | 125, cropped to enforcement status |
| 5 | Target repositories by what they are | Custom Properties work as filters. | 126 |
| 6 | Every production repository, in one filter | Admins see which repositories match before they apply it. | 127 |
| 7 | The whole ruleset on one page | People often came here to troubleshoot, so we made it easy to scan. | 125, full height |

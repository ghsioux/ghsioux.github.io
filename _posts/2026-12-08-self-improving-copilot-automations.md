---
layout: post
title: A Practical Guide to Self-Improving Copilot Automations
description: Build shared Copilot cloud automations that learn from real feedback, propose better prompts, tools, and triggers, and keep your team in control.
comments: false
tags: copilot copilot-app cloud-automations repository-agents self-improving
minute: 10
toc: true
toc_h_min: 2
toc_h_max: 2
mermaid: true
---

Hey, ninjas! 🥷 How have you been since our last adventure? The other day, while I was meditating under a waterfall, an old zen master told me: 

> "A blade sharpens itself only when it meets resistance."

I nodded wisely, though at the time his words felt as thick as the mist around us. Now the mist has lifted, so let's add a new technique to our arsenal: [self-improving cloud automations](https://blog.github.com/changelog/2026-10-28-copilot-automations-now-learn-from-outcomes-and-self-improve/).

## 1 - Agents That Live in Your Repositories

Copilot automations can be [personal or shared](https://docs.github.com/en/enterprise-cloud@latest/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/about-automations#personal-and-shared-automations), and they can run in the cloud or [locally in the Copilot app](https://docs.github.com/en/enterprise-cloud@latest/copilot/how-tos/github-copilot-app/using-automations). In this blog post, we'll focus on shared cloud automations, since the whole team benefits from them. 

A good way to picture them is as **agents that live in your repositories**. You define their mission once: a prompt, the triggers that wake them up, and the tools they're allowed to use (including tools from MCP servers). They can run on a schedule, react to repository events, or be started through an API.

There are plenty of missions you can give these agents. If you often find yourself repeating the same prompt, that's a good candidate for an automation. And since any automation can be triggered through the API, external systems can call them too: a Sentry alert could start an automation that investigates the bug with the Sentry MCP server and opens a fix. 🔥

For instance, here are the cloud automations for the repository I use for my demos:

![The Automations page of my demo repository, listing five automation groups: Security alert remediation, Feature delivery and learning, Tech debt cleanup, Sentry bug fixing, and Confluence docs upkeep](/assets/images/2026-12-08-self-improving-copilot-automations/demo-repo-automations.png "Automation groups in my demo repository")

Before digging into the details of an automation, let's understand the self-improvement loop.

## 2 - The Self-Improvement Loop

An automation can run standalone or as part of an **automation group**. We're focusing on groups here, because that's where the self-improvement loop happens. Automations in a group with the same ownership share persistent artifact storage for results, decisions, and feedback, so one member can learn from what another did.

A self-improving group often has two or three automations with the following roles:

```mermaid
flowchart TD
  G(["Automation group"])
  G --> W(["Worker: implements a feature, updates docs..."])
  G --> A(["Assessor: collects feedback on outcomes"])
  G --> I(["Improver: proposes configuration changes"])
  style G fill:#f6f8fa,stroke:#24292f,stroke-width:2px
  style W fill:#dafbe1,stroke:#2da44e,stroke-width:2px
  style A fill:#ddf4ff,stroke:#0969da,stroke-width:2px
  style I fill:#fbefff,stroke:#8250df,stroke-width:2px
```

The assessor and improver can be combined into one automation depending on how much separation you want between responsibilities and permissions. They typically run on a weekly schedule, allowing time for useful feedback to accumulate.

Now, let's follow the loop:

<svg width="0" height="0" aria-hidden="true" style="position: absolute;">
  <defs>
    <linearGradient id="assessor-improver-colors" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="50%" stop-color="#ddf4ff" />
      <stop offset="50%" stop-color="#fbefff" />
    </linearGradient>
  </defs>
</svg>
<style>
  .mermaid .cluster[id="S3"] > rect {
    fill: url(#assessor-improver-colors) !important;
  }

  .automation-loop-steps > li::marker {
    color: var(--link-color);
    font-weight: bold;
  }
</style>

<div markdown="1" style="margin-top: 1.5rem; margin-bottom: 2.5rem;">

```mermaid
%%{init: {"flowchart": {"rankSpacing": 35, "nodeSpacing": 20, "padding": 8}}}%%
flowchart LR
  subgraph S1 ["⚙️ Worker"]
    direction TB
    W(["1 · Work<br>triggered"]) --> O(["2 · Outcome<br>delivered"])
  end
  subgraph S2 ["👥 Humans & machines"]
    F(["3 · Feedback<br>given"])
  end
  subgraph S3 ["💡 Assessor + improver"]
    P(["4 · Proposal<br>created"])
  end
  subgraph S4 ["🥷 You"]
    R(["5 · Proposal<br>reviewed"])
  end
  S1 --> S2 -- "collected<br>over time" --> S3 --> S4
  S1 loopback@<-. "if approved, the next run<br>uses the improved setup" .-> S4
  style S1 fill:#dafbe1,stroke:#2da44e
  style S2 fill:#fff8c5,stroke:#bf8700
  style S3 stroke:#8250df
  style S4 fill:#f6f8fa,stroke:#24292f
```

</div>

1. A trigger (e.g. an issue labeled, a code scanning alert, an API call) starts the worker, which performs its mission.
2. The worker delivers an outcome, such as a pull request or an updated page.
3. Humans and machines can react to that outcome through comments, discussions, CI checks, Copilot code review, etc.
4. Periodically (e.g. weekly), the assessor evaluates the feedback collected on the worker's outcomes, and the improver uses that evidence to [propose improvements](https://docs.github.com/en/enterprise-cloud@latest/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/about-automations#proposed-improvements) to the worker's prompt, tools, or triggers.
5. You approve or dismiss the proposal. If approved, the worker uses the updated configuration on its next run. Self-improving doesn't mean self-approving (unless you check `Automatically apply proposed prompt improvements` in the automation's settings).
{: .automation-loop-steps }

It's worth noting that there may be no proposal if there isn't enough relevant feedback. And remember, we're refining the worker automation's configuration, not retraining the underlying AI model.

Enough theory. Let's put our agents to work.

## 3 - Use case: From Feature Requests to Better PRs

For our example, we'll keep it simple with a group of two automations:

| Automation | Mission | Trigger |
| --- | --- | --- |
| Feature implementer | Implement a labeled issue and open a PR for human review. Never merge it. | An issue receives the `ai:implement` label. |
| Instruction improver | Read human feedback on the implementer's recent PRs and propose a focused improvement to its instructions. | Weekly schedule. |

Let's start by creating it.

### 3.1 - Creating the Group in One Prompt

If you have access to the Copilot app, creating cloud automations is straightforward: it has built-in skills for creating automations and automation groups. Describe the workflow you want, and let Copilot help design the group, its prompts, triggers, and tools.

You can use a prompt similar to the following to create such an automation group:

{% include codeHeader.html %}
```text
I want to create a shared cloud self-improving automation group for
building new features in this repo.

When we put the label `ai:implement` on a GitHub issue, the feature
implementer automation should implement the request and open a pull
request for human review. Nothing gets merged without one of us.

A second automation should run weekly. It should look at up to the
last 5 pull requests opened by this group's feature implementer
(even one is enough to start), read human review comments, and
propose one focused improvement to the implementer's instructions.
Other pull requests, like Dependabot's, don't count.

Learn from those human review comments only.

Look at the repository and propose the group, including its prompts,
triggers, tools, and shared artifacts. Don't start a run yet.
```

<script>
document.querySelectorAll('.code-header .copy-code-button').forEach(function (button) {
  var block = button.closest('.code-header').nextElementSibling;
  button.addEventListener('click', function () {
    navigator.clipboard.writeText(block.querySelector('code').innerText.trim()).then(function () {
      button.innerText = 'Copied!';
      setTimeout(function () { button.innerText = 'Copy code'; }, 2000);
    });
  });
});
</script>

Copilot loads its built-in skills for creating automation groups and automations, then inspects the repository:

![Copilot app session with the creation prompt, showing the automation-group-creator and automation-creator skills loaded before Copilot inspects the repository](/assets/images/2026-12-08-self-improving-copilot-automations/app-skills-loaded.png "Copilot loading its automation skills")

Copilot then proposes a plan: the automations it wants to create and what each one will do. You can refine that plan with it, or approve it directly, and Copilot creates the automations for you.

![Copilot app session confirming it created the Feature delivery and learning shared cloud group, with the Feature implementer and Instruction improver both paused](/assets/images/2026-12-08-self-improving-copilot-automations/app-group-created.png "Copilot creating the automation group")

Want to see the whole conversation? A nice feature of the Copilot app is that you can export any session to a secret gist with the `/export-gist` command. [Here's a redacted gist of mine](https://gist.github.com/ghsioux/29f758969bcc66e4638e1879666e2780).

In my repository, I can then access the automation group from the **Agents** tab, under **Automations**. Here is what the newly created group looks like:

![The Feature delivery and learning group in the repository's Agents tab, with its description and two shared automations: Instruction improver and Feature implementer](/assets/images/2026-12-08-self-improving-copilot-automations/automation-group.png "The shared cloud automation group")

If I click on one of the automations, I can see more details, such as its prompt and its triggers. Each automation also has its own tools, model, and [AI credit limits](https://docs.github.com/en/enterprise-cloud@latest/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/about-automations#controlling-costs-with-ai-credits-limits) in its configuration (feel free to click the `Edit` button to see all the available options):

![The Feature implementer automation page, showing its Issue labeled trigger, its instructions, its tools, and its status](/assets/images/2026-12-08-self-improving-copilot-automations/feature-implementer.png "The feature implementer automation")

> 💡 No Copilot app access? You can also [create automations with Copilot](https://docs.github.com/en/enterprise-cloud@latest/copilot/how-tos/use-copilot-agents/cloud-agent/create-automations#creating-an-automation-with-copilot) from your repository's **Agents → Automations → Create automation → Create with agent**. Automations can also be created and managed from the Agents window in VS Code.

With our group in place, it's time to give the feature implementer its first mission.

### 3.2 - Putting the Worker to Work

Imagine our repository is a supply application with a product catalog, and we want to add three small features: product sorting, a clear-search button, and a grid/list view. Each issue needs clear scope, acceptance criteria, and a few focused tests.

For example, let's add the `ai:implement` label to this issue:

![Issue #33, "Add alphabetical sorting to the product catalog", with its context and user story, and the ai:implement label applied](/assets/images/2026-12-08-self-improving-copilot-automations/feature-issue-ai-implement.png "Issue #33 with the ai:implement label")

Adding the label automatically triggered a run of the worker automation. We can follow that run from the group's **Runs** tab:

![The group's Runs tab showing the Feature implementer running for issue #33, triggered by the Issue labeled event](/assets/images/2026-12-08-self-improving-copilot-automations/feature-automation-run.png "Worker automation run for issue #33")

Opening the run reveals its progress updates and the tools it uses as it works through the issue:

![The Feature implementer run for issue #33, showing progress updates and the tools it used before opening a pull request](/assets/images/2026-12-08-self-improving-copilot-automations/feature-automation-run-details.png "Feature implementer run details")

After a few minutes, the run opened a pull request:

![A pull request, "Add alphabetical sorting to the product catalog", opened by Copilot and awaiting human review](/assets/images/2026-12-08-self-improving-copilot-automations/feature-pull-request.png "Pull request opened by Copilot")

So far, we've created the group and its automations, and watched the worker do its job: here, delivering a pull request in our repository.

### 3.3 - Closing the Loop

After labeling the two other issues and a few more runs, the feature implementer has opened all three pull requests. We now have several changes to review and gather feedback from:

![Three pull requests opened by Copilot for the product catalog: a grid/list toggle, a clear-search button, and alphabetical sorting](/assets/images/2026-12-08-self-improving-copilot-automations/feature-pull-requests.png "The feature implementer's three pull requests")

Now comes the part every maintainer recognizes: your team has expectations that weren't explicitly written anywhere, neither in the issue nor in the worker's prompt.

In our case, these expectations show up as human PR review comments: missing keyboard navigation, a broken mobile layout, or poor dark-mode handling. Here are mine on one of the PRs:

![Three human review comments requesting keyboard-only testing, dark-mode contrast and focus-ring checks, and a usability test at a 320px viewport](/assets/images/2026-12-08-self-improving-copilot-automations/review-comments.png "Human review comments on a feature PR")

My colleagues and I left similar feedback on the other PRs. That human feedback is exactly what the instruction improver uses to improve the feature implementer.

Here's a run of the instruction improver: it saved its assessment in the group's shared storage and submitted a proposal to update the worker's prompt for human review:

![The Instruction improver run citing human review comments on three PRs and proposing a keyboard navigation testing requirement, pending human review](/assets/images/2026-12-08-self-improving-copilot-automations/review-learner-run.png "Instruction improver run")

The blue light bulb next to the feature implementer means a proposed improvement is ready for review:

![The Feature delivery and learning group with a blue light bulb next to the Feature implementer and the tooltip "Review proposed improvement for Feature implementer"](/assets/images/2026-12-08-self-improving-copilot-automations/proposed-improvement-indicator.png "Proposed improvement indicator")

Open it to see the proposed changes to the worker's prompt:

![The proposal diff on the Feature implementer prompt, adding focused keyboard navigation tests for interactive controls, with Dismiss and Apply buttons](/assets/images/2026-12-08-self-improving-copilot-automations/proposed-prompt-diff.png "Proposed prompt changes")

If you look at the prompt I used to create the group in [section 3.1](#31---creating-the-group-in-one-prompt), I asked the instruction improver to propose one focused improvement per run. Small, single-purpose changes are easier to review, and if one doesn't help, it's easy to spot and revert. This time, it chose keyboard navigation; the other feedback can be picked up in future runs.

From there, you can apply the proposal or dismiss it.

## 4 - Feedback Isn't Only PR Reviews

Hold on, disciples of the dojo: this one deserves its own section. **Feedback doesn't have to be human PR review comments, and the outcome doesn't even have to live on GitHub**.

Take this automation group, for example:

![The Confluence docs upkeep group with two shared automations: Human documentation feedback improver and Confluence documentation writer](/assets/images/2026-12-08-self-improving-copilot-automations/confluence-automation-group.png "The Confluence docs upkeep automation group")

The Confluence documentation writer automation updates the documentation in Confluence when a pull request is merged, using the repository's [configured Atlassian MCP connection](https://docs.github.com/en/enterprise-cloud@latest/copilot/how-tos/copilot-on-github/customize-copilot/configure-mcp-servers#example-atlassian).

Below, you can see an example of the documentation updated by Copilot in Confluence, with a comment left by a user asking to split a long step into smaller sub-steps:

![The Confluence page "OctoCAT Supply - Product and technical guide" with a human comment saying step 2 is too long and should be split into smaller sub-steps](/assets/images/2026-12-08-self-improving-copilot-automations/confluence-page-comment.png "A human comment on the Confluence page updated by Copilot")

The comments people leave on that updated documentation are what influence the improvement proposal. To read them, the improver, which runs weekly, also uses the Atlassian MCP server, as you can see in its tools:

![The Human documentation feedback improver page, with a weekly schedule trigger and the atlassian-rovo-mcp tools in its tool list](/assets/images/2026-12-08-self-improving-copilot-automations/confluence-improver-tools.png "The improver automation with the Atlassian MCP server in its tools")

And here is the resulting proposal on the documentation writer, which turns that comment into a general rule: keep each step focused on one user action:

![The Confluence documentation writer page with the improvement proposal "Keep affected usage steps focused on one action" and its prompt diff, adding an instruction to keep each numbered usage step focused on one user action](/assets/images/2026-12-08-self-improving-copilot-automations/confluence-proposal.png "The improvement proposal based on the Confluence comment")

More generally, anything Copilot can reach, through its built-in tools or MCP servers, can serve as feedback: support tickets, community discussions, chat threads, etc. It's up to you to give the automations access to those sources, and to tell Copilot which feedback to learn from when you create the automation group (e.g. in your prompt to the Copilot app).

The pattern stays the same. Only the feedback source and the place where the outcome lives change.

## 5 - From One Dojo to Enterprise Scale

We've seen how an automation can turn feedback into better prompts, tools, and triggers. But the journey doesn't stop there.

For another take on learning from experience, explore [**Copilot Dreaming**](https://docs.github.com/en/enterprise-cloud@latest/copilot/concepts/prompting-and-context/copilot-dreaming). It maintains memories and repository guidance using eligible agent sessions and PR review feedback. Memories can change automatically, while checked-in instruction and skill changes are proposed through PRs.

Now, what happens when one dojo becomes hundreds of agents across your enterprise, and you need to monitor and govern them all? That's another story, for another tale to come. But for those who want a sneak peek, take a look at [**Central Agentic Ops (CAO)**](https://githubnext.github.io/gh-cao/) from GitHub Next.

And remember, shinobi: automate what Copilot does, but never automate your learning or your critical thinking. The path to the summit is long, and only from there can you look down on the clouds below.

Gasshō 🙏

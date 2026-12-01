# Company brain templates for AI agents

> A company brain is the shared memory a company and its AI work from: what the company knows, how it works and what it has decided, kept in one place that people and AI tools both read and update.

These are Palette's company brain templates: folders of plain Markdown that give a company brain its structure. Company OS is our company brain template. The spaces and pages below build on it, one area of work at a time.

A company brain built from them is a source of truth your team owns: plain files outside any AI vendor, kept current by your team and its agents under rules the team sets.

Every template works with any AI agent that reads files, such as Claude Code, Codex, Gemini CLI and Mistral Vibe. In [Palette](https://palette.team), a new workspace starts with Company OS, and the Templates page adds the spaces, pages and skills.

## What is in this repo?

The repo holds one company brain template, Company OS, and the spaces, pages and skills that build on it.

| Template | What it is for | In this repo | On palette.team |
|---|---|---|---|
| **Company OS** | The whole company in one folder: who you are, your people, your areas of work, your customers and your projects | [`starters/company-os-core`](starters/company-os-core/) | [Company OS](https://palette.team/marketplace/company-os) |
| **GTM OS** | Your go-to-market strategy, your sales story, the playbooks for selling, content and launches, and a launch kit | [`spaces/gtm`](spaces/gtm/) | [GTM OS](https://palette.team/marketplace/gtm-os) |
| **Product OS** | What users say, the open questions, the strategy and the specs, each linked to its evidence | [`spaces/product`](spaces/product/) | [Product OS](https://palette.team/marketplace/product-os) |
| **Project OS** | How the team runs projects: starting one, recording its decisions, the ways of working and the formats | [`spaces/project`](spaces/project/) | [Project OS](https://palette.team/marketplace/project-os) |
| **Accounts** | How the team works its accounts: the sales approach, call prep, account health and reviews | [`spaces/accounts`](spaces/accounts/) | [Accounts](https://palette.team/marketplace/accounts) |
| **Content** | Every piece the company ships, from the first draft to the published link, with the playbook and the voice check | [`spaces/content`](spaces/content/) | [Content](https://palette.team/marketplace/content) |
| **Design** | The design team's principles, rules, process and design system | [`spaces/design`](spaces/design/) | |

### Pages and skills

Each one adds a page, such as the weekly update or one page per launch, or a skill. For a page, your agent writes the first version from your tools, and refreshes it when you ask.

| Template | What it is for |
|---|---|
| [Weekly update](artifacts/weekly-update/) | The week's update to the team, written from Linear, GitHub, Slack and the calendar |
| [Roadmap](artifacts/roadmap/) | Now, next and later, from the projects in Linear and the specs in your docs, with a view for customers |
| [Decision log](artifacts/decision-log/) | Every decision the team took, with the why, the who and the thread it came from |
| [Projects overview](artifacts/project-overview/) | Every project on one page: status, milestones, who is on what and what changed |
| [Launch plan](artifacts/launch-plan/) | One launch on one page: the countdown, the checklist per workstream, the comms and the timeline |
| [Release notes](artifacts/release-notes/) | What shipped this week, written for customers from the pull requests and the issues |
| [Sprint review](artifacts/sprint-review/) | The cycle's review: planned against done, what carried over and what is worth showing |
| [Goals check-in](artifacts/goals-checkin/) | The quarter's goals with this week's numbers and a confidence per key result |
| [Team capacity](artifacts/team-capacity/) | Who has room next week, from the calendar and the work assigned in Linear |
| [Feedback digest](artifacts/feedback-digest/) | The week's customer feedback sorted into themes, with the quotes and the counts |
| [Competitor watch](artifacts/competitor-watch/) | What the competitors did this week, with a profile per competitor |
| [Content calendar](artifacts/content-calendar/) | What goes out, when, on which channel and in what state |
| [Marketing scoreboard](artifacts/marketing-scoreboard/) | Signups, leads, visits and paying teams against the year goal |
| [Workspace heal](artifacts/workspace-heal/) ([its page](https://palette.team/marketplace/workspace-heal)) | A skill that checks the workspace for broken links and unfinished pages, and makes the safe fixes when you ask |

### Earlier versions

The folders at the top of the repo, such as [`company-os/`](company-os/), [`gtm-os/`](gtm-os/) and [`product-os/`](product-os/), hold the earlier versions that older releases of the Palette app install. Two templates are only there for now: [Competitor Analysis](competitor-analysis/) ([its page](https://palette.team/marketplace/competitor-analysis)) and [Presentations](presentations/) ([its page](https://palette.team/marketplace/presentations)).

## What does the Company OS folder structure look like?

Company OS gives the whole company one folder, with a folder each for the company, its people, its areas of work, its customers and its projects.

```
company/      who you are: the company, brand, products, market, shared formats
people/       one folder per person
spaces/       one folder per area of work, such as go-to-market, product or design
customers/    one folder per customer, client or account
projects/     one folder per project
README.md     the map of the workspace
AGENTS.md     how agents work here, with CLAUDE.md and GEMINI.md pointing to it
SETUP.md      the first session's steps, deleted when setup is done
.agents/      file conventions and one page per command
lessons.md    what to do differently next time
log.md        what happened, and what was decided
```

The full tree is in [`starters/company-os-core/_install/`](starters/company-os-core/_install/).

## How do I use a template with Claude Code, Codex, Gemini CLI or Mistral Vibe?

Copy the files and open them in your agent. You don't need an app or a package for this. Copy into a place that doesn't hold the template yet: a copied file replaces any file with the same name, such as a page your team already filled in.

1. **Start with Company OS.** Copy the contents of [`starters/company-os-core/_install/`](starters/company-os-core/_install/) into a new folder, open the folder in your agent, and ask it to follow `SETUP.md`. `AGENTS.md` holds the rules every agent shares. `CLAUDE.md`, `GEMINI.md` and `.vibe/AGENTS.md` point Claude Code, Gemini CLI and Mistral Vibe to it, and Codex reads `AGENTS.md` directly.
2. **Add a space.** Copy the contents of a space's `_install/` folder, hidden files included, into a new `spaces/<folder>/` in your workspace. Then give your agent the space's `_scaffold/setup.md` and ask it to follow it. It registers the space and fills in the owner and the dates.
3. **Add a page or a skill.** Copy the contents of its `_install/` folder, hidden files included. A page goes into the folder where it belongs. A skill goes to the root of the workspace, so it lands in `.claude/skills/`. Then ask your agent to finish the install as [How each type installs](GUIDELINES.md#how-each-type-installs) describes. For a page, that means filling in the owner and the dates, adding the process to `processes/README.md` and running it once.

## How do the templates work in Palette?

[Palette](https://palette.team) is the company brain for your team and its agents. When you create a workspace in the Palette app, it starts with Company OS. The app's Templates page shows the spaces, pages and skills. When you pick one, the app takes a checkpoint, so you can undo, and a session sets the template up in the workspace. When the session is done, click **Save to workspace**, so the change reaches your team.

To start, go to [palette.team/get-started](https://palette.team/get-started).

## How is a company brain built from these files?

- **One folder of Markdown.** People and agents read the same files, so what one person settles is there for the next one.
- **Rules in `AGENTS.md`.** Each workspace and each space says how agents work there.
- **Memory in `lessons.md` and `log.md`.** Every level keeps what was learned and what was decided.
- **Drafts wait for a yes.** Agents show a draft or an import first, and write it after someone on the team agrees. Pages written from imported material stay marked as not confirmed until someone checks them.
- **Links, not copies.** A space reads the company, people, customer and project pages instead of copying them, so each fact lives in one place.

## Licence

Every template is free to use, copy and change under the [MIT licence](LICENSE).

## Contributing

The catalog is curated. Read [`CONTRIBUTING.md`](CONTRIBUTING.md) and [`GUIDELINES.md`](GUIDELINES.md) before you open an issue or a pull request.

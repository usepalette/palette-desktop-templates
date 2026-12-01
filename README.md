# Company brain templates for AI agents

> A company brain is the shared memory a company and its AI work from: what the company knows, how it works and what it has decided, kept in one place that people and AI tools both read and update.

These are Palette's company brain templates: folders of plain Markdown that give a company brain its structure. Company OS is our company brain template. The spaces and pages below build on it, one area of work at a time.

Every template works with any AI agent that reads files, such as Claude Code, Codex, Gemini CLI and Mistral Vibe. In [Palette](https://palette.team), the Templates page installs them for you.

## What is in this repo?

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

Each one is a single page or skill that your agent keeps up to date from your tools.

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
| [Workspace heal](artifacts/workspace-heal/) | A skill that checks the workspace for broken links and unfinished pages, and fixes what is safe |

## How do I use a template with Claude Code, Codex, Gemini CLI or Mistral Vibe?

Copy the files and open them in your agent. Nothing needs installing.

1. **Start with Company OS.** Copy the contents of [`starters/company-os-core/_install/`](starters/company-os-core/_install/) into a new folder, open the folder in your agent, and ask it to follow `SETUP.md`. `AGENTS.md` holds the rules every agent shares. `CLAUDE.md`, `GEMINI.md` and `.vibe/AGENTS.md` point Claude Code, Gemini CLI and Mistral Vibe to it, and Codex reads `AGENTS.md` directly.
2. **Add a space.** Copy a space's `_install/` folder to `spaces/<folder>/` in your workspace. Then give your agent the space's `_scaffold/setup.md` and ask it to follow it.
3. **Add a page or a skill.** Copy its `_install/` folder into the folder where it belongs, and ask your agent to run the process it brings. A skill goes to the root of the workspace, so it lands in `.claude/skills/`.

## How do the templates work in Palette?

[Palette](https://palette.team) is the company brain for your team and its agents. The Palette app shows these templates on its Templates page and installs one with a click. Before it adds a space or a page to a workspace, it takes a checkpoint, so you can undo, and a session fits the template to the workspace.

## How is a company brain built from these files?

- **One folder of Markdown.** People and agents read the same files, so what one person settles is there for the next one.
- **Rules in `AGENTS.md`.** Each workspace and each space says how agents work there.
- **Memory in `lessons.md` and `log.md`.** Every level keeps what was learned and what was decided.
- **Links, not copies.** A space reads the company, people, customer and project pages instead of copying them, so each fact lives in one place.

## Licence

Every template is free to use, copy and change under the [MIT licence](LICENSE).

## Contributing

The catalog is curated. Read [`CONTRIBUTING.md`](CONTRIBUTING.md) and [`GUIDELINES.md`](GUIDELINES.md) before you open an issue or a pull request.

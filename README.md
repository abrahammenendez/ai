# ai

Most of my personal AI setup: my own skills, Claude Code settings, and the third-party skills and MCPs I use in some projects.

## Requirements

Node.js, for `npx`.

## Setup

```bash
./setup.sh install
```

This does two things:

- Copies [claude/settings.json](claude/settings.json) to `~/.claude/settings.json`. When your file differs, it shows the difference and asks first. Your original is kept as `~/.claude/settings.json.before`.
- Installs the skills below with [skills](https://github.com/vercel-labs/skills). Each skill is kept once in `~/.agents/skills`, which Codex reads, and linked into `~/.claude/skills` for Claude Code.

To update, run `git pull && ./setup.sh install`. To undo, run `./setup.sh uninstall`: it removes these skills and restores your original settings.

To install only my skills, without cloning the repo or changing your settings:

```bash
npx skills add abrahammenendez/ai
```

## Skills

Mine, in [skills/](skills):

| Skill | Use it to |
|---|---|
| `agentsmd` | Create and maintain a project's AGENTS.md |
| `readme` | Write and update a README.md |
| `gitignore` | Write and update a .gitignore from the [github/gitignore](https://github.com/github/gitignore) templates |
| `find-skills-for-project` | Find, vet and install skills for the project's stack. Run it by name; run it again when the stack changes |
| `create-public-gh-repo` | Create a new open-source GitHub repo with its license, settings and templates in place. Run it by name in the new project's empty folder |

From [mattpocock/skills](https://github.com/mattpocock/skills):

| Skill | Use it to |
|---|---|
| `handoff` | Write a handoff note so another session or agent can continue the work |
| `teach` | Learn a topic over several sessions |
| `grill-me` | Get interviewed about a plan until every decision is made. Uses `grilling` |
| `wait-what` | Get the last message explained again in plain words |
| `writing-for-agents` | Write skills and AGENTS.md files that agents follow |

From [janestreet/agent_skills](https://github.com/janestreet/agent_skills):

| Skill | Use it to |
|---|---|
| `socratic-tutor` | Takes you from your current level to genuine mastery of a topic using the maieutic (Socratic) method over several sessions |

Optional (not installed):
- `emilkowalski/skills`
- `Kotlin/kotlin-agent-skills`
- `yalishevant/kotlin-backend-agent-skills`
- `confluentinc/agent-skills`
- `apollographql/skills`
- `vercel-labs/agent-skills`
- `vercel/next.js`
- `GoogleChrome/modern-web-guidance`
- `android/skills`
- `microsoft/playwright-cli`
- `figma/mcp-server-guide`
- `openai/skills`
- `trailofbits/skills`
- `supabase/agent-skills`
- `planetscale/database-skills`
- `mongodb/agent-skills`
- `redis/agent-skills`
- `oracle/skills`
- `docker/skills`
- `hashicorp/agent-skills`
- `aws/agent-toolkit-for-aws`
- `microsoft/azure-skills`
- `google/skills`
- `grafana/skills`
- `datadog-labs/agent-skills`
- `JetBrains/skills`
- `expo/skills`
- `awslabs/agent-plugins`
- `Kotlin/kotlin-backend-agent-skills`

## Settings

- Claude Code: [claude/settings.json](claude/settings.json), **which `setup.sh` installs**.
- ChatGPT Codex: not kept here, because the ChatGPT app writes its own config file.

## Goated prompts

- Just a list of good useful prompts: [GOATED-PROMPTS.md](GOATED-PROMPTS.md). `setup.sh` **doesn't do anything with them**.

## MCP servers & Plugins

The MCP servers and connectors/plugins I like to use. `setup.sh` **doesn't install them**.

- GitHub
- Gmail
- Google Calendar
- Google Drive
- Google Docs
- Google Sheets
- Google Slides
- Spotify
- Claude Docs
- Claude in Chrome
- Control Chrome
- Granola
- Superlogical Rex
- Notion
- Firecrawl
- Hevy

Optional:
- Chrome DevTools
- Vercel
- Cloudflare
- Sentry
- Figma
- Linear
- Microsoft Learn (also comes with the Microsoft Docs plugin)
- Microsoft Azure
- Grafana Cloud
- Playwright
- Datadog
- AWS
- Supabase
- Confluent (Kafka, Flink)
- Redis
- Terraform
- Google Cloud
- GoogleCloudPlatform/sre-plugin

## License

[MIT](LICENSE)

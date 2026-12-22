# software-developer-skills

15 skills for planning, code quality, security, and AI engineering. Each folder has its own `SKILL.md`, README, and prompt checks. The instructions use the open [Agent Skills format](https://agentskills.io/specification); discovery and tool access depend on the app running the model.

## Repository family

| Repository | Focus | Skills |
|---|---|---:|
| [software-developer-skills](https://github.com/vibe-lee/software-developer-skills) | General engineering, security, AI | 15 |
| [frontend-developer-skills](https://github.com/vibe-lee/frontend-developer-skills) | UI, accessibility, SEO | 7 |
| [backend-developer-skills](https://github.com/vibe-lee/backend-developer-skills) | Services, APIs, data | 10 |
| [devops-skills](https://github.com/vibe-lee/devops-skills) | CI, delivery, and cloud infrastructure | 18 |

## Skills

These general engineering and AI skills remain in this repository. Frontend, backend, and delivery skills have their own repositories.

### Planning and code quality

| Skill | What it does |
|---|---|
| [codebase-onboarding](codebase-onboarding/README.md) | Map an unfamiliar repository. |
| [issue-to-spec](issue-to-spec/README.md) | Turn an issue into acceptance criteria. |
| [change-impact-analysis](change-impact-analysis/README.md) | Trace what a proposed change affects. |
| [implementation-plan](implementation-plan/README.md) | Plan a defined code change. |
| [systematic-debugging](systematic-debugging/README.md) | Find the cause of a bug or failing test. |
| [test-strategy](test-strategy/README.md) | Design focused test coverage. |
| [code-review](code-review/README.md) | Review a diff for actionable defects. |
| [safe-refactoring](safe-refactoring/README.md) | Improve structure while preserving behavior. |

### Security

| Skill | What it does |
|---|---|
| [security-review](security-review/README.md) | Find concrete security weaknesses. |
| [vulnerability-triage](vulnerability-triage/README.md) | Assess a reported vulnerability and verify its fix. |

### AI engineering

| Skill | What it does |
|---|---|
| [llm-evaluation-design](llm-evaluation-design/README.md) | Design representative evaluations for AI features. |
| [rag-quality-investigation](rag-quality-investigation/README.md) | Trace retrieval and answer failures in RAG systems. |
| [prompt-change-management](prompt-change-management/README.md) | Version, compare, and roll out prompt changes. |
| [ai-observability](ai-observability/README.md) | Instrument AI latency, errors, cost, and quality signals. |
| [model-fallback-design](model-fallback-design/README.md) | Design safe behavior when an AI model fails. |

## Prompt and safety examples

Every skill has an `examples.md` with requests that should and should not activate it. Skills involving live systems, sensitive data, external writes, or irreversible changes also include a concrete safety example and a matching rule in `SKILL.md`. These examples describe expected behavior; live client activation and output quality require separate testing.

## Naming convention

Skill folders use lowercase words separated by hyphens, and the `name` in `SKILL.md` matches the folder. Use `domain-job` when a platform or domain changes how the job is done, such as `terraform-plan-review`; use a short job name when the context is already clear, such as `code-review`. Treat published names as stable installation paths.

## Optional connections

GitHub or a security scanner can supply live vulnerability alerts. AI tracing and evaluation services can supply production examples and run results. All 15 skills can work from repository files, sanitized records, and supplied logs without those connections. Keep credentials in the host app or project secret store.

## Install a skill

### GitHub CLI

With [GitHub CLI 2.90.0 or later](https://cli.github.com/manual/gh_skill_install), install a specific skill by its path. For example:

```bash
gh skill install vibe-lee/software-developer-skills systematic-debugging/SKILL.md --agent codex --scope user
```

Replace `systematic-debugging` with another folder name from the table. Change `codex` to another [supported agent](https://cli.github.com/manual/gh_skill_install) and use `--scope project` to install only in the current project. This installs from GitHub without a marketplace listing. `gh skill` is in preview, so the manual instructions below remain available.

### Manual installation

1. Download or clone this repository.
2. Choose a skill from the table above. Keep its complete folder together, including `SKILL.md` and any supporting files it contains.
3. Copy that folder into a skills directory for your platform. For example, a Codex project install of `systematic-debugging` ends at `.agents/skills/systematic-debugging/SKILL.md`.
4. Read the skill's README for its own prerequisites and example requests. Never put API keys inside a skill folder.

| Platform | One project | All local projects | Platform guidance |
|---|---|---|---|
| Claude Code | `.claude/skills/` | `~/.claude/skills/` | [Claude Code](https://code.claude.com/docs/en/skills) |
| Codex app and CLI | `.agents/skills/` | `~/.agents/skills/` | [OpenAI](https://developers.openai.com/api/reference/cli) |
| Cursor | `.cursor/skills/` or `.agents/skills/` | `~/.cursor/skills/` or `~/.agents/skills/` | [Cursor](https://forum.cursor.com/t/cursor-agent-skills-in-agents-skills/161142) |
| Gemini CLI | `.gemini/skills/` or `.agents/skills/` | `~/.gemini/skills/` or `~/.agents/skills/` | [Gemini CLI](https://geminicli.com/docs/cli/skills/) |
| GitHub Copilot | `.github/skills/`, `.claude/skills/`, or `.agents/skills/` | `~/.copilot/skills/` or `~/.agents/skills/` | [GitHub Copilot](https://docs.github.com/en/copilot/concepts/customizations/agent-skills) |
| OpenCode | `.opencode/skills/` or `.agents/skills/` | `~/.config/opencode/skills/` or `~/.agents/skills/` | [OpenCode](https://opencode.ai/docs/skills/) |

The `.agents/skills/` project directory is shared by Codex, Cursor, Gemini CLI, GitHub Copilot, and OpenCode in the cited guidance. Claude Code documents `.claude/skills/`; use a copy or supported link there if you also use it. Install the **skill folder** under the directory shown above, not just its files.

Start a new session after installation and ask for a task matching the skill's description. Gemini CLI can list skills with `/skills list` and refresh with `/skills reload`; Copilot CLI also has `/skills reload`. Claude Code can invoke a skill with `/<skill-name>`. Other clients may use a picker or automatic matching.

## Chat apps

- **ChatGPT:** Where Skills is available, use **Plugins > Skills > Add > Upload from your computer** and select the skill package. Plan and workspace settings can affect availability. See [OpenAI's Skills guide](https://help.openai.com/en/articles/20001066-skills-in-chatgpt).
- **Claude chat:** ZIP the skill folder with `SKILL.md` inside it, then use Claude's current Skills or Plugins upload flow. See [Claude's upload guide](https://support.claude.com/en/articles/12512180-use-skills-in-claude) and [packaging guide](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills).
- **Other LLM chats:** Use the app's Agent Skills import flow if available. Otherwise paste `SKILL.md` and any referenced material needed for the task into the conversation. That provides instructions for the current chat without persistent skill discovery. Scripts and connections require the app to provide the relevant tools and access.

## Check an installation or update

Ask one request that should activate the skill and one nearby request that should not. If routing is wrong, improve the `description` in its `SKILL.md`. To update, replace the installed skill folder and refresh or restart the client; re-upload in chat apps when required.

These paths were checked on 2026-12-21. Platform behavior may change; follow the linked vendor guidance if discovery or upload differs.

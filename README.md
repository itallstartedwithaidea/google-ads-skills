# Google Ads Skills for Claude

> **This repository has been superseded by [Agent Skills](https://github.com/itallstartedwithaidea/agent-skills)**, which includes all Google Ads skills plus 60+ additional skills across 10 categories.

## Migration

All Google Ads skills from this repo are available in the new repository under `skills/google-ads/`:

```bash
git clone https://github.com/itallstartedwithaidea/agent-skills.git
```

The new repo adds:
- YAML frontmatter per the [Agent Skills specification](https://github.com/agentskills/agentskills)
- Cross-category skill references
- 1,000-pattern knowledge base integration
- Support for Claude Code, Cursor, Codex, and Gemini CLI

**Go to [agent-skills](https://github.com/itallstartedwithaidea/agent-skills) →**

## Install in Claude Code

The original skills still install from this repo:

```
/plugin install google-ads-full --marketplace itallstartedwithaidea/google-ads-skills
/plugin install google-ads-readonly --marketplace itallstartedwithaidea/google-ads-skills
/plugin install google-ads-mcp-only --marketplace itallstartedwithaidea/google-ads-skills
```

For all 26 Google Ads skills, use agent-skills instead:

```
/plugin marketplace add itallstartedwithaidea/agent-skills
/plugin install google-ads-skills@googleadsagent-skills
```

---

Built by [John Williams](https://itallstartedwithaidea.com) | Powered by [googleadsagent.ai](https://googleadsagent.ai)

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

## Use Buddy without any setup

**[Buddy by Ahmeego](https://ahmeego.com)** is our hosted Google Ads agent. Nothing to install and no API keys:

- **Inside Claude, Cursor or Gemini CLI:** add the connector `https://mcp.ahmeego.com/mcp` and sign in with Google ([setup guide](https://ahmeego.com/docs/mcp/))
- **On the web:** [ahmeego.com](https://ahmeego.com)
- **On your phone:** [iPhone and Android](https://ahmeego.com/apps/)

Buddy reads Google Ads, Analytics and Search Console, and shows you every change before it is made.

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

Built by [John Williams](https://itallstartedwithaidea.com) | Powered by [ahmeego.com](https://ahmeego.com)

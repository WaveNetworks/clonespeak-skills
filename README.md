# Clonespeak for Claude

Build [Clonespeak](https://clonespeak.com) video funnels by talking to Claude: it makes the pages, writes what your AI clone
says, adds the questions, branches and A/B splits, and tells you what the videos will cost. It never spends money: you press
Render in Clonespeak.

## Claude Code

```
/plugin marketplace add WaveNetworks/clonespeak-skills
/plugin install clonespeak@clonespeak
```

This installs the funnel skill and the Clonespeak connector. The first time Claude uses it, sign in with your Clonespeak account.

## Claude (web, desktop, phone)

1. **Settings › Connectors › Add custom connector**, address `https://clonespeak.com/clonespeak/api/index.php?mcp=1`, then sign in.
2. **Settings › Capabilities › Skills**: upload `clonespeak-funnels.zip` from the [latest release](../../releases/latest)
   (or from Clonespeak › Connect › AI assistants).

## What's here

- `plugins/clonespeak/skills/clonespeak-funnels/SKILL.md`: how Clonespeak funnels work and how to build ones that convert.
- `plugins/clonespeak/.mcp.json`: the connector.

This repository is published automatically from Clonespeak on every release; changes made here are overwritten.
Disconnect any assistant from Clonespeak › Connect › AI assistants.

# Align

A skill for **Claude Code** and **Codex** that saves your exact request, keeps the agent’s plan separate and checks the result against your words.

If “speed up search without losing results” becomes “speed up search” in the plan, I still want both parts tested.

**[Download ZIP](https://github.com/adrienbeyk/awesome-skills/raw/refs/heads/main/downloads/align.zip)** · [Read the skill](SKILL.md) · [All six skills](https://github.com/adrienbeyk/awesome-skills)

## Install

From your project folder, run this with Node.js 22.20 or newer.

```sh
npx skills add adrienbeyk/align
```

Or unzip the download and copy the `align` folder into `~/.claude/skills/` for Claude Code or `~/.agents/skills/` for Codex.

## Try it in a new chat

**Claude Code**

```text
/align Speed up search. Show me any files missing from the results.
```

**Codex**

```text
$align Add CSV export. Keep the filters and column order I see on screen.
```

---

[Adrien Beyk](https://adrienbeyk.substack.com/) · [Viventium AI](https://www.viventium.ai/)

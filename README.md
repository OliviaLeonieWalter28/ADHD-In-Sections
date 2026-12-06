# ADHD in sections agent skill

Agent skill inspired by "I-have-ADHD" skill but answer is divided into 3 sections: **Do this** (minimal steps), **Detailed Explanation** (optional), **Summary** (plain-words recap of the explanation).

## Skills

| Skill | What it does |
|---|---|
| [adhd-sections](skills/adhd-sections/SKILL.md) | Structures replies for a reader with ADHD in three fixed sections: **Do this** (minimal steps), **Detailed Explanation** (optional), **Summary** (plain-words recap of the explanation). |

## Claude

**Claude app (claude.ai / desktop):** download the skill folder (`skills/adhd-sections`), zip it, and upload it as a skill in the Claude app's settings.

**Claude Code:** copy the skill folder into `~/.claude/skills/` (for all projects) or `.claude/skills/` in a project.

Turn it on with `/adhd-sections` and off again with "stop adhd sections".

## Cursor

Cursor reads the same `SKILL.md` format, so there are two ways to use it.

### Option A: as a skill (turn on when you want it)

Install it once for all your projects by copying the folder into `~/.cursor/skills/`.

macOS / Linux:

```bash
git clone https://github.com/OliviaLeonieWalter28/ADHD-In-Sections.git /tmp/adhd-in-sections
mkdir -p ~/.cursor/skills
cp -r /tmp/adhd-in-sections/skills/adhd-sections ~/.cursor/skills/
```

Windows (PowerShell):

```powershell
git clone https://github.com/OliviaLeonieWalter28/ADHD-In-Sections.git "$env:TEMP\adhd-in-sections"
New-Item -ItemType Directory -Force "$HOME\.cursor\skills" | Out-Null
Copy-Item -Recurse "$env:TEMP\adhd-in-sections\skills\adhd-sections" "$HOME\.cursor\skills\"
```

Restart Cursor, then type `/adhd-sections` in Agent chat.

For one project only, put the folder in that project's `.cursor/skills/` instead.

> If you already installed it for Claude Code in `~/.claude/skills/`, Cursor picks it up from there too. No second copy needed.

### Option B: as an always-on rule

Use this if you want every Cursor chat in a project to use the three sections without typing anything.

Copy [`cursor/rules/adhd-sections.mdc`](cursor/rules/adhd-sections.mdc) into the project's `.cursor/rules/` folder. Say "stop adhd sections" in a chat to switch it off there.

Don't use Option A and B together in the same project. They do the same thing.

## Keeping the files in sync

`cursor/rules/adhd-sections.mdc` is a copy of `skills/adhd-sections/SKILL.md` with Cursor rule frontmatter (`alwaysApply: true`) and a different on/off line. When you change the skill, update the rule too.

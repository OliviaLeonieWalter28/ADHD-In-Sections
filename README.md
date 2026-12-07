# ADHD in sections agent skill

Agent skills inspired by the "I-have-ADHD" skill, but every answer is divided into 3 sections:

- **adhd-sections:** **Do this** (minimal steps), **Detailed Explanation** (optional), **Summary** (plain-words recap of the explanation).
- **adhd-sections-for-code:** a version for coding that works in ask mode (it suggests code but never edits your files): **Do this** (the code and exactly where to add it), **Detailed Explanation** (a walkthrough of that code), **Summary** (the critical changes).
- **adhd-sections-explain:** for questions where you just want something explained, with nothing to do: **Simple text** (the answer in the simplest, most human words), **Detailed text** (optional, for going deeper), **Summary** (a quick-check recap).

## Skills

| Skill | What it does |
|---|---|
| [adhd-sections](skills/adhd-sections/SKILL.md) | Structures replies for a reader with ADHD in three fixed sections: **Do this** (minimal steps), **Detailed Explanation** (optional), **Summary** (plain-words recap of the explanation). |
| [adhd-sections-for-code](skills/adhd-sections-for-code/SKILL.md) | Code version, in ask mode (suggests code, never edits your files): **Do this** (the code and exactly where to add it), **Detailed Explanation** (walkthrough of that code), **Summary** (the critical changes). |
| [adhd-sections-explain](skills/adhd-sections-explain/SKILL.md) | Explanation version, for questions with nothing to do: **Simple text** (plain, human answer), **Detailed text** (optional deeper explanation), **Summary** (quick-check recap). |

## Claude

**Claude app (claude.ai / desktop):** download the skill folder (`skills/adhd-sections`), zip it, and upload it as a skill in the Claude app's settings.

**Claude Code:** copy the skill folder into `~/.claude/skills/` (for all projects) or `.claude/skills/` in a project.

Turn it on with `/adhd-sections` (or `/adhd-sections-for-code`, `/adhd-sections-explain`) and off again with "stop adhd sections".

## Cursor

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

For the other versions, do the same with `skills/adhd-sections-for-code` and `skills/adhd-sections-explain`.

Restart Cursor, then type `/adhd-sections`, `/adhd-sections-for-code` or `/adhd-sections-explain` in Agent chat. The code version works best in Cursor's **Ask** mode, which can't edit files either.

For one project only, put the folder in that project's `.cursor/skills/` instead.

> If you already installed it for Claude Code in `~/.claude/skills/`, Cursor picks it up from there too. No second copy needed.

### Option B: as an always-on rule

Use this if you want every Cursor chat in a project to use the three sections without typing anything.

Copy [`cursor/rules/adhd-sections.mdc`](cursor/rules/adhd-sections.mdc) into the project's `.cursor/rules/` folder. Say "stop adhd sections" in a chat to switch it off there.

Don't use Option A and B together in the same project. They do the same thing.

## Keeping the files in sync

`cursor/rules/adhd-sections.mdc` is a copy of `skills/adhd-sections/SKILL.md` with Cursor rule frontmatter (`alwaysApply: true`) and a different on/off line. When you change the skill, update the rule too.

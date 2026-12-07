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

## GitHub Copilot (VS Code, Visual Studio, Copilot CLI)

GitHub Copilot reads the same `SKILL.md` format, so the skills work as they are.

Install them once for all your projects by copying the folders into `~/.copilot/skills/`.

macOS / Linux:

```bash
git clone https://github.com/OliviaLeonieWalter28/ADHD-In-Sections.git /tmp/adhd-in-sections
mkdir -p ~/.copilot/skills
cp -r /tmp/adhd-in-sections/skills/* ~/.copilot/skills/
```

Windows (PowerShell):

```powershell
git clone https://github.com/OliviaLeonieWalter28/ADHD-In-Sections.git "$env:TEMP\adhd-in-sections"
New-Item -ItemType Directory -Force "$HOME\.copilot\skills" | Out-Null
Copy-Item -Recurse "$env:TEMP\adhd-in-sections\skills\*" "$HOME\.copilot\skills\"
```

For one project only, put the folders in that project's `.github/skills/` instead.

Reload VS Code, then type `/` in Copilot Chat and pick `adhd-sections`, `adhd-sections-for-code` or `adhd-sections-explain`. The code version fits Copilot's **Ask** mode best, since it suggests code instead of editing files.

> In VS Code, skills in `~/.claude/skills/` are picked up too, so if you already installed them for Claude Code you may not need a second copy.

## Microsoft 365 Copilot

Microsoft 365 Copilot doesn't use `SKILL.md` files. Instead, make one **agent** per skill with Agent Builder. This needs a Microsoft 365 work or school account where creating agents is allowed.

1. Open the Microsoft 365 Copilot app and choose **Create agent** (or **New agent**).
2. Choose **Skip to configure** (the Configure tab).
3. Fill in the fields from the table below.
4. For **Instructions**, open the skill's `instructions.md` file, click **Copy raw file** on GitHub, and paste it in.
5. Click **Create**. Then pick the agent in Copilot's side panel whenever you want that format.

| Agent | Name | Description | Instructions | Suggested starter prompts |
|---|---|---|---|---|
| adhd-sections | ADHD Sections | Structure replies for a reader with ADHD in three fixed sections: Do this (minimal steps), Detailed Explanation (optional), Summary (plain-words recap of the explanation). | [instructions.md](copilot/m365/adhd-sections/instructions.md) | "How do I set up a Python virtual environment?" · "How do I make a pivot table in Excel?" |
| adhd-sections-for-code | ADHD Sections for Code | Code version of adhd-sections, in ask mode: Do this (code and where to put it), Detailed Explanation (walkthrough of that code), Summary (the critical changes). | [instructions.md](copilot/m365/adhd-sections-for-code/instructions.md) | "Add a dark mode toggle to my React app" · "Why does this function return undefined?" |
| adhd-sections-explain | ADHD Sections Explain | Explanation version of adhd-sections, for questions with nothing to do: Simple text (plain, human answer), Detailed text (optional deeper explanation), Summary (quick-check recap). | [instructions.md](copilot/m365/adhd-sections-explain/instructions.md) | "What is the difference between a process and a thread?" · "What does an API actually do?" |

The instructions are always on inside the agent. Say "stop adhd sections" to get normal replies in that chat.

## Keeping the files in sync

`cursor/rules/adhd-sections.mdc` is a copy of `skills/adhd-sections/SKILL.md` with Cursor rule frontmatter (`alwaysApply: true`) and a different on/off line. When you change the skill, update the rule too.

The same goes for `copilot/m365/*/instructions.md`: each is the skill's text without the frontmatter, with an always-on line instead of the `/` command. When you change a skill, update its Microsoft 365 instructions too.

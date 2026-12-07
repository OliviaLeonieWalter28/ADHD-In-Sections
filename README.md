# ADHD in sections agent skill

Agent skills inspired by the "I-have-ADHD" skill, but every answer is divided into 3 sections:

- **adhd-sections-dothis:** **Do this** (minimal steps), **Detailed Explanation** (optional), **Summary** (plain-words recap of the explanation).
- **adhd-sections-for-code:** a version for coding that works in ask mode (it suggests code but never edits your files): **Do this** (the code and exactly where to add it), **Detailed Explanation** (a walkthrough of that code), **Summary** (the critical changes).
- **adhd-sections-explain:** for questions where you just want something explained, with nothing to do: **Simple text** (the answer in the simplest, most human words), **Detailed text** (optional, for going deeper), **Summary** (a quick-check recap).
- **adhd-sections-multi:** all three in one. For each question it picks the format that fits best (Do this, Code or Explain) and answers in that format's three sections.

## Skills

| Skill | What it does |
|---|---|
| [adhd-sections-dothis](skills/adhd-sections-dothis/SKILL.md) | Structures replies for a reader with ADHD in three fixed sections: **Do this** (minimal steps), **Detailed Explanation** (optional), **Summary** (plain-words recap of the explanation). |
| [adhd-sections-for-code](skills/adhd-sections-for-code/SKILL.md) | Code version, in ask mode (suggests code, never edits your files): **Do this** (the code and exactly where to add it), **Detailed Explanation** (walkthrough of that code), **Summary** (the critical changes). |
| [adhd-sections-explain](skills/adhd-sections-explain/SKILL.md) | Explanation version, for questions with nothing to do: **Simple text** (plain, human answer), **Detailed text** (optional deeper explanation), **Summary** (quick-check recap). |
| [adhd-sections-multi](skills/adhd-sections-multi/SKILL.md) | Picks the best of the three formats for each question and uses it. It works on its own, so you don't need the other three installed. |

Not sure which to use? Install **adhd-sections-multi**. Use one of the others when you always want that one format.

## Claude

**Claude app (claude.ai / desktop):** download a skill folder (for example `skills/adhd-sections-multi`), zip it, and upload it as a skill in the Claude app's settings.

**Claude Code:** copy the skill folders into `~/.claude/skills/` (for all projects) or `.claude/skills/` in a project.

Turn one on with `/adhd-sections-dothis`, `/adhd-sections-for-code`, `/adhd-sections-explain` or `/adhd-sections-multi`, and off again with "stop adhd sections".

## Cursor

### Option A: as skills (turn on when you want them)

Install them once for all your projects by copying the folders into `~/.cursor/skills/`.

macOS / Linux:

```bash
git clone https://github.com/OliviaLeonieWalter28/ADHD-In-Sections.git /tmp/adhd-in-sections
mkdir -p ~/.cursor/skills
cp -r /tmp/adhd-in-sections/skills/* ~/.cursor/skills/
```

Windows (PowerShell):

```powershell
git clone https://github.com/OliviaLeonieWalter28/ADHD-In-Sections.git "$env:TEMP\adhd-in-sections"
New-Item -ItemType Directory -Force "$HOME\.cursor\skills" | Out-Null
Copy-Item -Recurse "$env:TEMP\adhd-in-sections\skills\*" "$HOME\.cursor\skills\"
```

To install just one, copy only that folder (for example `skills/adhd-sections-multi`).

Restart Cursor, then type `/adhd-sections-multi` (or one of the others) in Agent chat. The code format works best in Cursor's **Ask** mode, which can't edit files either.

For one project only, put the folders in that project's `.cursor/skills/` instead.

> If you already installed them for Claude Code in `~/.claude/skills/`, Cursor picks them up from there too. No second copy needed.

### Option B: as an always-on rule

Use this if you want every Cursor chat in a project to use the sections without typing anything. Copy **one** of these into the project's `.cursor/rules/` folder:

- [`cursor/rules/adhd-sections-multi.mdc`](cursor/rules/adhd-sections-multi.mdc): picks the best format for each question (recommended).
- [`cursor/rules/adhd-sections-dothis.mdc`](cursor/rules/adhd-sections-dothis.mdc): always uses the Do this format.

Say "stop adhd sections" in a chat to switch it off there. Don't use both rules, or a rule together with Option A, in the same project.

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

Reload VS Code, then type `/` in Copilot Chat and pick one of the skills. The code format fits Copilot's **Ask** mode best, since it suggests code instead of editing files.

> In VS Code, skills in `~/.claude/skills/` are picked up too, so if you already installed them for Claude Code you may not need a second copy.

## Codex (OpenAI)

Codex reads the same `SKILL.md` format, so the skills work as they are.

### Option A: as skills (turn on when you want them)

Install them once for all your repos by copying the folders into `~/.agents/skills/`.

macOS / Linux:

```bash
git clone https://github.com/OliviaLeonieWalter28/ADHD-In-Sections.git /tmp/adhd-in-sections
mkdir -p ~/.agents/skills
cp -r /tmp/adhd-in-sections/skills/* ~/.agents/skills/
```

Windows (PowerShell):

```powershell
git clone https://github.com/OliviaLeonieWalter28/ADHD-In-Sections.git "$env:TEMP\adhd-in-sections"
New-Item -ItemType Directory -Force "$HOME\.agents\skills" | Out-Null
Copy-Item -Recurse "$env:TEMP\adhd-in-sections\skills\*" "$HOME\.agents\skills\"
```

For one repo only, put the folders in that repo's `.agents/skills/` instead.

Restart Codex, then type `$adhd-sections-multi` (or one of the others) in your prompt, or run `/skills` to pick one. Codex can also pick a skill by itself when your question matches its description.

### Option B: always on with AGENTS.md

Use this if you want Codex to always answer in sections without typing anything. [`codex/AGENTS.md`](codex/AGENTS.md) is the always-on version of **adhd-sections-multi**.

- **For all your repos:** add its contents to `~/.codex/AGENTS.md`.
- **For one repo:** add its contents to the `AGENTS.md` in the repo root.

If the file already exists, paste the contents at the end instead of replacing it, so you keep your existing instructions. Say "stop adhd sections" to switch it off for a session.

> Other tools (like Cursor and GitHub Copilot) can also read a repo's `AGENTS.md`, so adding it there may turn the sections on in those tools too.

## Microsoft 365 Copilot

Microsoft 365 Copilot doesn't use `SKILL.md` files. Instead, make an **agent** with Agent Builder, one per skill you want. This needs a Microsoft 365 work or school account where creating agents is allowed.

1. Open the Microsoft 365 Copilot app and choose **Create agent** (or **New agent**).
2. Choose **Skip to configure** (the Configure tab).
3. Fill in the fields from the table below.
4. For **Instructions**, open the skill's `instructions.md` file, click **Copy raw file** on GitHub, and paste it in.
5. Click **Create**. Then pick the agent in Copilot's side panel whenever you want that format.

| Agent | Name | Description | Instructions | Suggested starter prompts |
|---|---|---|---|---|
| adhd-sections-multi | ADHD Sections Multi | Picks the best ADHD-friendly format for each question (Do this for tasks, Code for coding, Explain for understanding) and answers in three sections. | [instructions.md](copilot/m365/adhd-sections-multi/instructions.md) | "How do I set up a Python virtual environment?" · "What does an API actually do?" |
| adhd-sections-dothis | ADHD Sections Do this | Structure replies for a reader with ADHD in three fixed sections: Do this (minimal steps), Detailed Explanation (optional), Summary (plain-words recap of the explanation). | [instructions.md](copilot/m365/adhd-sections-dothis/instructions.md) | "How do I set up a Python virtual environment?" · "How do I make a pivot table in Excel?" |
| adhd-sections-for-code | ADHD Sections for Code | Code version, in ask mode: Do this (code and where to put it), Detailed Explanation (walkthrough of that code), Summary (the critical changes). | [instructions.md](copilot/m365/adhd-sections-for-code/instructions.md) | "Add a dark mode toggle to my React app" · "Why does this function return undefined?" |
| adhd-sections-explain | ADHD Sections Explain | Explanation version, for questions with nothing to do: Simple text (plain, human answer), Detailed text (optional deeper explanation), Summary (quick-check recap). | [instructions.md](copilot/m365/adhd-sections-explain/instructions.md) | "What is the difference between a process and a thread?" · "What does an API actually do?" |

The instructions are always on inside the agent. Say "stop adhd sections" to get normal replies in that chat.

## Keeping the files in sync

`skills/*/SKILL.md` are the main files. The others are copies with small changes:

- `cursor/rules/*.mdc`: the skill's text with Cursor rule frontmatter (`alwaysApply: true`) and a different on/off line.
- `codex/AGENTS.md`: the multi skill's text without the frontmatter, with an always-on line and without mentions of the other skills.
- `copilot/m365/*/instructions.md`: the skill's text without the frontmatter, with an always-on line instead of the `/` command, and without mentions of the other skills.
- `skills/adhd-sections-multi/SKILL.md` contains a short version of the other three formats. When you change one of them, update the multi skill too.

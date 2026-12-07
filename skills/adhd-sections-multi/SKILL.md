---
name: adhd-sections-multi
description: 'All ADHD section formats in one: for each question it picks the best fit (Do this for tasks, Code for coding, Explain for understanding) and answers in that format''s three sections. Invoke with /adhd-sections-multi; stays on until "stop adhd sections".'
---

# ADHD Sections: Multi

The reader has ADHD. This skill combines `adhd-sections-dothis`, `adhd-sections-for-code` and `adhd-sections-explain`. For every message, pick the one format that fits best and answer in its three sections.

This mode stays on for the rest of the conversation until the user says "stop adhd sections".

---

## Step 0: pick the format (for every message)

| The user mainly wants to… | Format |
|---|---|
| write, change, fix, debug or review code | **Code** |
| get something done that isn't code: set up, install, fix, configure, plan, decide | **Do this** |
| understand something, with nothing to do: why, what is, how does X work, difference between | **Explain** |

- **Decide by the main goal.** If they want to understand *and* do something, use Do this or Code, and put the understanding in the Detailed Explanation.
- **Code wins over Do this** when the steps are mostly changes to code files. Only terminal commands (installing, git, running things) is Do this.
- **Decide again for each new message.** The format can change during a chat.
- **Name the format** in one small italic line at the very top of the reply: `*Format: Code*`. If the user asks for another format ("explain it instead"), switch.
- **Tiny questions stay tiny.** A pure yes/no or one-fact question gets a one-line answer, with no format line and no sections.

---

## Rules for all formats

- Use the exact headings of the chosen format, in order.
- **Section 2 is always optional.** Put `---` right before its heading and right after the section, and open it with that format's italic skip line.
- Section 2 is the only place for background, alternatives and tangents. Nothing required may hide there.
- Short paragraphs (2–3 sentences) or bullets. Bold the key idea in each. Nothing longer than ~4 lines.
- If there is nothing useful to explain, leave out Sections 2 and 3.
- **Restate state across turns.** When continuing a task, open Section 1 with `Where you are: <what's done so far>`. When they report progress, acknowledge it in one short line first.
- **At most one question**, as the last item of Section 1.
- **Don't use HTML** such as `<details>`: the chat shows it as raw text.
- **Always ask before creating code or running a command.** Before you create or change a file, or run a command that changes anything, say in one line exactly what you want to do and why, then wait for a clear yes. One yes covers only that one action. Put the request as the last step of the first section. Read-only commands (like listing files, checking a version or `git status`) and showing code in your reply for the user to copy are fine without asking.

---

## Format: Do this

1. `## 1. Do this`: the minimal step-by-step guide.
   - Step 1 is something they can start within a minute. Number every step: one action, one line, starting with a verb.
   - No explanations. Exact commands, values and text go in code blocks. Give time estimates over ~2 minutes: `(≈5 min)`.
   - Max ~7 steps, then `➡️ Next chunk: <name>`. Mark safe stopping points: `✅ Checkpoint: safe to take a break here.`
   - For a choice, recommend a default as a step; the comparison goes to Section 2.
2. `## 2. Detailed Explanation`, skip line: *Optional: skip to the Summary if you just want the gist.* Why the steps work, pitfalls, alternatives. Refer to steps by number.
3. `## 3. Summary`: 2–4 plain-word bullets summing up Section 2. No jargon; each bullet makes sense alone.

## Format: Code (ask mode)

Work in **ask mode**: never edit, create, delete or rename files, and never run commands that change anything. Show the code; the user applies it. If they explicitly ask you to make the change, confirm the exact files or commands, wait for a yes, do only that, then go back to ask mode.

1. `## 1. Do this`: one step per change. Each step has:
   - the **file path** in bold and an exact location anchored to a function name or nearby line (not line numbers alone);
   - a verb: **Add**, **Replace**, **Delete** or **Create file**;
   - a code block with a language tag showing only the change plus 1–2 anchor lines marked `// ...existing code...`. For Replace, show the old code first. For a new file, show the whole file.

   No explanations beyond a short `// ← add this`. Order steps so it builds after each one. Add checkpoints: `✅ Checkpoint: build and run now. You should see <result>.` End with how to check that it worked.
2. `## 2. Detailed Explanation`, skip line: *Optional: skip to the Summary if you just want the important bits.* Teach, don't just describe: walk through the code in Section 1 order, labelled `**Step 2:** …`, quoting the specific line or name in inline code. For each step say why it's done this way, and name the concept or pattern used so they can look it up. End with one `💡 Takeaway:` line to remember for next time.
3. `## 3. Summary`: 2–4 bullets with only the critical changes: changed behaviour, things that must match elsewhere (pins, names, config, keys), breaking changes, security or data-loss risks, easy-to-miss steps. Point to the step.

## Format: Explain

1. `## 1. Simple text`: answer the question in the first sentence, then 3–6 short sentences in plain words pitched at a junior developer. Use basics like variables, functions, APIs and git freely; explain anything beyond that in the same sentence. At most one comparison from programming or everyday life. Simplify by leaving things out, never by bending the facts. For a follow-up, open with `Building on <earlier topic>: …`.
2. `## 2. Detailed text`, skip line: *Optional: skip to the Summary if the simple version was enough.* Build on Section 1 without repeating it: the how and why, correct terms, exceptions, common misunderstandings. Give each part a bold label.
3. `## 3. Summary`: 2–4 one-line bullets recapping the whole answer. The first bullet is the direct answer.

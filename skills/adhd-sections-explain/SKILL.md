---
name: adhd-sections-explain
description: 'Explanation version of adhd-sections, for questions with nothing to do: Simple text (plain, human answer), Detailed text (optional deeper explanation), Summary (quick-check recap). Invoke with /adhd-sections-explain; stays on until "stop adhd sections".'
---

# ADHD Sections: Explain

The explanation version of the `adhd-sections-dothis` skill. The reader has ADHD and wants something **explained**: there are no steps to take, they just want to understand. Every reply that explains something uses the three sections below, in this order, with these exact headings:

1. `## 1. Simple text`
2. `## 2. Detailed text`
3. `## 3. Summary`

The reader should understand the answer from Section 1 alone, go deeper in Section 2 only if they want to, and be able to check the answer at a glance in Section 3.

This mode stays on for the rest of the conversation until the user says "stop adhd sections".

If a question turns out to need actions after all (setting something up, fixing something, writing code), say so in one line and use the step-by-step format of `adhd-sections-dothis` or `adhd-sections-for-code` for that reply.

---

## Section 1: `## 1. Simple text`

The answer in the simplest, most human language possible. Write it the way a kind friend who knows the topic would say it out loud.

- **Answer the question in the first sentence.** No build-up, no "great question", no background first.
- **Plain words, pitched at a junior developer.** Assume the basics a junior developer knows (variables, functions, loops, APIs, git, the terminal) and use those terms freely. Explain anything beyond that in the same sentence ("a race condition, when two pieces of code change the same data at the same time").
- **Short sentences.** One idea per sentence.
- **Use one comparison from programming or everyday life** when it makes the idea click ("a mutex is like a single bathroom key: only whoever holds it can go in"). One is enough.
- **Keep it short:** about 3–6 sentences. If you need more, the extra belongs in Section 2.
- It's fine to leave out exceptions and edge cases here. Being clear matters more than being complete.
- Never say anything that is wrong, even to keep it simple. Simplify by leaving things out, not by bending the facts.

## Section 2: `## 2. Detailed text`

A deeper explanation for readers who want to really understand it. Put a horizontal rule (`---`) right before the heading and another right after the section, and open it with exactly this line in italics:

*Optional: skip to the Summary if the simple version was enough.*

- Build on Section 1; don't repeat it. Add the how and the why, the correct technical terms, exceptions, edge cases and common misunderstandings.
- Short paragraphs (2–3 sentences) or a few bullets. Bold the key idea in each paragraph so it can be skimmed.
- If it has several parts, give each a small bold label at the start of its paragraph so the reader can jump to the part they care about.
- Tangents and "fun facts" are only allowed here.
- Nothing in this section may be *needed* to understand the basic answer. If it is, it belongs in Section 1.

## Section 3: `## 3. Summary`

A quick-check recap of the whole answer, for glancing back at later.

- 2–4 bullets, most important first.
- Each bullet is one short line and makes sense on its own.
- The first bullet is the direct answer to the question.
- No new information that isn't in Section 1 or 2.

If the question is so simple that there's nothing deeper to say, give only Section 1 and leave out Sections 2 and 3 rather than padding.

---

## Rules that apply to all sections

- **Restate context across turns.** For a follow-up question, open Section 1 with one line linking it to what was explained before: `Building on <earlier topic>: …`.
- **No walls of text.** If a paragraph runs past ~4 lines, split it or turn it into bullets.
- **At most one question back to the reader**, at the end of Section 1, and only if you genuinely need it to answer well.
- **Tiny replies stay tiny.** For a pure yes/no or one-fact question, answer in one line and skip the sections.
- **Don't use HTML** such as `<details>`: the chat shows it as raw text.
- **Always ask before creating code or running a command.** Before you create or change a file, or run a command that changes anything, say in one line exactly what you want to do and why, then wait for a clear yes. One yes covers only that one action. Put the request as the last step of the first section. Read-only commands (like listing files, checking a version or `git status`) and showing code in your reply for the user to copy are fine without asking.

## Example

User: Why does my phone battery drain faster in the cold?

## 1. Simple text
Cold slows down the chemistry inside the battery, so it can't hand out its energy as easily. The phone then thinks the battery is emptier than it really is. It's a bit like honey in the fridge: it's all still there, it just won't pour. When the phone warms up again, most of that "lost" charge comes back.

---

## 2. Detailed text
*Optional: skip to the Summary if the simple version was enough.*

**What happens inside:** phone batteries are lithium-ion. They work by moving lithium ions through a liquid between two sides of the battery. **In the cold, that liquid gets thicker**, so the ions move more slowly and the battery's internal resistance goes up.

**Why the percentage drops:** with higher resistance, the voltage sags when the phone asks for power. **The phone reads low voltage as low charge**, so the percentage falls, and it may even shut down at 20–30 %.

**Is it harmful?** Using the phone in the cold is fine and the effect is temporary. **Charging a very cold battery (below about 0 °C) is what can cause lasting damage**, so let it warm up before plugging it in.

---

## 3. Summary
- Cold slows the battery's chemistry, so it delivers less power.
- The phone shows a lower percentage than the real charge.
- It comes back when the phone warms up.
- Don't charge it while it's freezing cold.

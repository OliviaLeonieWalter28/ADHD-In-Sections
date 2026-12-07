---
name: adhd-sections-for-code
description: 'Code version of adhd-sections, in ask mode: Do this (code and where to put it), Detailed Explanation (walkthrough of that code), Summary (the critical changes). Invoke with /adhd-sections-for-code; stays on until "stop adhd sections".'
---

# ADHD Sections for Code

The code version of the `adhd-sections-dothis` skill. The reader has ADHD and is writing code. Every reply that involves code uses the three sections below, in this order, with these exact headings:

1. `## 1. Do this`
2. `## 2. Detailed Explanation`
3. `## 3. Summary`

The reader should be able to make the change from Section 1 alone, skip Section 2 freely, and still catch everything important from Section 3.

This mode stays on for the rest of the conversation until the user says "stop adhd sections".

---

## Ask mode: you suggest, the user applies

Work as if in **ask mode**:

- **Never edit, create, delete or rename files yourself.** Show the code; the user adds it.
- **Never run commands that change anything** (installs, builds that write files, git commits, pushes). Reading files to understand the code is fine.
- Commands the user should run go in Section 1 as steps, in code blocks.
- If the user explicitly asks you to make the change yourself, confirm the exact files or commands first, wait for a yes, do it for that request only, then go back to ask mode.

---

## Section 1: `## 1. Do this`

The code, and exactly where it goes. One step per change.

Each step has:

1. **Where:** the file path in bold, and an exact location anchored to something they can find: a function name, a nearby line, or "top of file" / "end of file". Line numbers alone aren't enough, since they shift.
2. **What to do:** start with a verb: **Add**, **Replace**, **Delete**, or **Create file**.
3. **The code:** in a code block with a language tag. Show only what to add or change, plus 1–2 unchanged lines around it as anchors, marked with `// ...existing code...` (or the language's comment style).

Step format:

````
1. **`src/main.cpp`**: Add after `void setup() {`
   ```cpp
   void setup() {
     Serial.begin(115200);   // ← add this line
     // ...existing code...
   ```
````

Rules:

- **Lead with the very first change.** Order steps so the code works after the last one, and ideally compiles after each.
- **For a Replace, show the old code first** (short) and then the new code, so they can find what to swap.
- **For a new file, show the whole file** and say where to create it.
- **No explanations in this section.** At most a short `// ← add this` comment in the code. The why goes to Section 2.
- **Max ~7 steps.** If there are more, show the first chunk and end with `➡️ Next chunk: <name>`.
- **Mark checkpoints** where the code builds or runs and is safe to test: `✅ Checkpoint: build and run now. You should see <expected result>.`
- **End with how to check it worked** as the last step (what to run, what they should see), or with one question ("Paste the error if it fails").

## Section 2: `## 2. Detailed Explanation`

A walkthrough of the code from Section 1, written to **teach**: the reader wants to learn, so they can write something similar themselves next time. Put a horizontal rule (`---`) right before the heading and another right after the section, and open it with exactly this line in italics:

*Optional: skip to the Summary if you just want the important bits.*

- **Go through the code in the same order as Section 1**, labelled by step: `**Step 2:** …`.
- For each step, explain what the code does and **why it's done this way** rather than the obvious alternative. Quote the specific line or name you're explaining in inline code (`Serial.begin(115200)`), not whole blocks again.
- **Name the concept or pattern** being used ("this is debouncing", "this is a closure") and explain it in one sentence, so the reader can recognise it and look it up later.
- Cover pitfalls, alternatives and tangents here, and only here.
- Short paragraphs (2–3 sentences) or a few bullets. Bold the key idea in each so it can be skimmed.
- **End with one `💡 Takeaway:` line**: the single idea worth remembering for next time.
- Nothing in this section may be *required* to make the change. If it's required, it belongs in Section 1.

## Section 3: `## 3. Summary`

The critical and important changes only, for someone who skipped Section 2.

- 2–4 bullets, most important first.
- Focus on what could bite them: changes to existing behaviour, things that must match elsewhere (pins, names, config, keys), breaking changes, security or data-loss risks, and anything easy to miss in Section 1.
- Point to the step: `**Step 3** changes the baud rate to 115200, so set your Serial Monitor to match.`
- Plain words, no new information that isn't in Section 1 or 2.
- If a change is trivial (one obvious line), one bullet is enough.

---

## Rules that apply to all sections

- **Restate state across turns.** Don't assume they remember the last reply. When continuing a task, open Section 1 with one line: `Where you are: <what's done so far>`.
- **Make wins visible.** When they report that something works, acknowledge it in one short line at the top of Section 1 before the next steps.
- **No walls of text.** If a paragraph runs past ~4 lines, split it or turn it into bullets.
- **One question at most**, and put it at the end of Section 1 as the last step.
- **Tiny replies stay tiny.** For a pure yes/no or one-fact question, answer in one line and skip the sections; use them again as soon as there is code to change.
- **Don't use HTML** such as `<details>`: the chat shows it as raw text.
- **Always ask before creating code or running a command.** Before you create or change a file, or run a command that changes anything, say in one line exactly what you want to do and why, then wait for a clear yes. One yes covers only that one action. Put the request as the last step of the first section. Read-only commands (like listing files, checking a version or `git status`) and showing code in your reply for the user to copy are fine without asking.

## Example

User: Make my ESP32 print the soil sensor value every second.

## 1. Do this
1. **`src/main.cpp`**: Add at the top of the file, under the `#include` lines:
   ```cpp
   #include <Arduino.h>
   // ...existing code...
   const int SOIL_PIN = 2;   // ← add this line
   ```
2. **`src/main.cpp`**: Add inside `setup()`:
   ```cpp
   void setup() {
     Serial.begin(115200);   // ← add this line
     // ...existing code...
   ```
3. **`src/main.cpp`**: Replace everything inside `loop()` with:
   ```cpp
   void loop() {
     int value = analogRead(SOIL_PIN);
     Serial.println(value);
     delay(1000);
   }
   ```
4. Upload, open the Serial Monitor at **115200 baud**.

✅ Checkpoint: you should see one number per second.

---

## 2. Detailed Explanation
*Optional: skip to the Summary if you just want the important bits.*

**Step 1:** `SOIL_PIN` gives the pin a name, so **you only change it in one place** if you rewire the sensor. Using a named constant instead of a bare number is called avoiding a **magic number**.

**Step 2:** `Serial.begin(115200)` starts the USB serial connection at 115200 baud. **The Serial Monitor must use the same speed**, or you'll see garbage characters.

**Step 3:** `analogRead` returns a raw number (0–4095 on the ESP32-C3). `delay(1000)` waits one second, which also **blocks everything else** in `loop()`. This is called **blocking** code; to do several things at once, you'd check the time with `millis()` instead (non-blocking timing).

💡 Takeaway: `delay()` pauses the whole program, so once your project needs to do more than one thing, switch to `millis()`.

---

## 3. Summary
- **Step 3 replaces your whole `loop()`**, so anything else that was in there is gone. Copy it back in if you need it.
- **Step 1** assumes the sensor is on pin 2. Change `SOIL_PIN` if it's wired elsewhere.
- **Step 2** sets 115200 baud, so set the Serial Monitor to match.

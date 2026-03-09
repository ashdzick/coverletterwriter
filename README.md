# Cover Letter Template

A standalone system for drafting cover letters and resume edits in your voice. Give it a job analysis (from any source — a match analyzer, your own notes, or a pasted breakdown) plus your resume and voice rules, and get a short, specific letter and targeted resume suggestions. No other tools or folders required.

---

## Files in This System

**system-prompt.md** — The startup file. Paste this into your AI tool's system prompt or project instructions. Replace [YOUR NAME] with your name. It tells the assistant what to read, how to draft, and where to save output.

**voice/voice-rules.md** — Your voice and tone rules. Covers register, format, and what your writing is not. Fill this in so cover letters sound like you.

**voice/avoid-patterns.md** — Phrases and structures to flag or cut. Grows over time as you notice patterns.

**cover-letter-rules.md** — Cover letter–specific rules (openers, closers, register). Layers on top of the voice files.

**samples.md** — 2–4 cover letters (or excerpts) you're happy with. The model calibrates to these instead of generic professional tone.

**Resumes/** — Drop your resume PDF(s) here. Multiple versions are fine.

**Analyses/** — Optional. Put job analysis files here (e.g. from a job match analyzer), or paste the analysis in the chat when you start. The system needs a structured breakdown: fit vs. role, proof points, gaps, strategic notes.

**Company-Research/** — Optional. Company research files (one per company) let the system reference specific values or context in the opening.

**Output/** — Cover letter drafts and the index live here. One file per role; the system creates and updates them.

---

## How to Get Started

You need four things before your first draft:

1. **system-prompt.md** — Load it (see integration options below). Replace [YOUR NAME] with your name.
2. **voice/voice-rules.md** and **voice/avoid-patterns.md** — Fill in with how you actually write. The more specific, the better.
3. **cover-letter-rules.md** — Add your cover letter–specific rules (what to avoid, register).
4. **samples.md** — Add 2–4 cover letter samples. This is the highest-leverage step; it gives the model an actual target.

Then add at least one resume to **Resumes/** and have a job analysis ready — either in **Analyses/** or to paste when you start.

---

## First Run

1. Load the system prompt and voice/samples files (via your AI tool’s project or instructions).
2. Provide a job analysis: paste it in the chat or point the assistant to a file in Analyses/.
3. The assistant loads your resume, drafts the letter, and asks for revisions before saving.
4. After you approve, it saves to Output/ and updates the index. It can then suggest resume edits for that role.
5. When you’ve sent the letter, tell the assistant and it will update the status to Applied.

---

## How the System Grows

Every draft stays in Output/ with an index row. Over time you’ll refine voice-rules and avoid-patterns as you spot phrases that slip through. Add samples as you write letters you’re happy with. The system doesn’t depend on any other app or folder — it’s fully self-contained.

---

## Detailed Instructions

### Just Getting Started

Download the files (use "Download Raw File" for each). Copy the contents of **system-prompt.md** into Claude or ChatGPT; replace [YOUR NAME]. Upload voice/voice-rules.md, voice/avoid-patterns.md, cover-letter-rules.md, and samples.md as attachments. Upload your resume. Paste your job analysis into the conversation when you’re ready to draft. The assistant will guide you; you can save the draft it returns into a file yourself, or use a project so it can write to Output/.

### Use This as a Claude Project

1. Create a new Project at [claude.ai](https://claude.ai).
2. In Project Settings, paste **system-prompt.md** into Custom Instructions and replace [YOUR NAME].
3. Upload the voice folder files, cover-letter-rules.md, samples.md, and your resume(s) as Project files.
4. Add an Analyses/ folder to your project if you want to store analysis files; otherwise paste analyses into the chat.

Claude will read your files at the start of each session. For Cowork-style use (where Claude writes directly to Output/), use the Cowork option below.

### Use This in a Cowork Session

This is the smoothest setup: Claude reads and writes files directly on your machine, so drafts and the index stay in sync.

1. Put the whole template folder (including voice/, Resumes/, Analyses/, Output/) on your computer.
2. Start a Cowork session and point it at this folder.
3. Tell Claude to read **system-prompt.md** and follow it. Replace [YOUR NAME] in the prompt first.

Claude will load voice rules and samples, use analyses from the folder or from your message, save drafts to Output/, and update the index.

---

## Pairing With a Job Analyzer

This template works with any job analysis — your own notes, a spreadsheet, or output from a job match analyzer. If you use a match analyzer that produces structured output (fit score, qualification table, strategic notes), that output is ideal: put it in Analyses/ or paste it when you start. No analyzer is required; the only requirement is that you have (or paste) something that spells out how you match the role and what to address.

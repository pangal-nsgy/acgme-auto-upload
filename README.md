# ACGME Case Log Auto-Upload 🏥

**Log your surgical cases into ACGME without doing the tedious form-filling yourself.**

You bring your cases in *any* form — a screenshot, a photo of a list, a CSV, an Excel export,
even just a typed list. Claude figures out the CPT codes and ACGME categories, saves you a
clean file, and walks you through uploading everything in batches through your browser.

Built by a Stanford neurosurgery resident, for co-residents. No coding required.

---

## What you need (one-time setup, ~5 min)

1. **[Claude Code](https://claude.com/claude-code)** installed (the CLI, or the desktop/VS Code app).
2. **Google Chrome** + the **Claude for Chrome** browser extension (lets Claude drive web
   pages for you). Claude will help you turn this on.
3. An **ACGME account** you can log into (you'll do the login yourself — Claude never sees
   your password).

That's it. You do **not** need to know how to code, write CSVs, or look up CPT codes.

---

## How to use it (the whole thing)

```bash
# 1. Get this repo onto your machine
git clone https://github.com/pangal-nsgy/acgme-auto-upload.git
cd acgme-auto-upload

# 2. Open Claude Code here
claude
```

Then just tell Claude:

> **"Help me upload my cases to ACGME."**

Claude reads its built-in instructions (`CLAUDE.md`) and takes it from there. It will:

1. **Ask what form your cases are in** — drop in a screenshot, a CSV, an Excel file, or paste
   a list.
2. **Read and organize them** into a clean table.
3. **Map each procedure to a CPT code** + ACGME category (flagging anything it's unsure about
   so you can confirm — this is your training record, so accuracy matters).
4. **Show you the mapped cases** to review and fix before anything is uploaded.
5. **Save a clean CSV** you get to keep (stored locally, never uploaded to GitHub).
6. **Walk you through connecting Chrome** and logging into ACGME.
7. **Upload your cases in batches**, filling out the form for each one and checking that your
   case count went up.

You stay in control the whole way — Claude shows you the first case before submitting and
asks before doing anything it can't undo.

---

## Bring your cases however you have them

| You have… | Do this |
|---|---|
| 📸 A screenshot or photo of your case list | Drag the image into the chat |
| 📊 A CSV or Excel file | Tell Claude the file name (put it in this folder) |
| 📄 A Google Sheet | File → Download → CSV, then point Claude at it |
| ✍️ Just a list in your head / a text note | Paste it or describe the cases |
| 🆕 Nothing organized yet | Fill in `templates/case_log_template.csv` |

Messy is fine. Mixed sources are fine. Claude sorts it out.

---

## Your data stays private 🔒

- Your real cases are saved in the **`my_cases/`** folder, which is **gitignored** — it never
  gets committed or pushed to GitHub.
- Screenshots and photos are gitignored too.
- ACGME logs are meant to be **de-identified** (date, procedure, attending, CPT — no patient
  names or MRNs). If your input has patient identifiers, Claude leaves them out of the saved
  file.

---

## What's in this repo

| File / folder | What it is |
|---|---|
| `CLAUDE.md` | The instructions Claude reads to run the whole workflow (the "brain") |
| `CPT_MAPPING.md` | Reference: procedure → CPT code → ACGME category |
| `templates/case_log_template.csv` | The clean format, with example rows |
| `examples/` | Worked examples: a messy input and the mapped result |
| `my_cases/` | (gitignored) Where *your* mapped case files get saved |

---

## For residents at other programs

This was built around Stanford's sites and a neurosurgery case mix, but it works anywhere —
just have Claude swap in **your institution's site list** (in `CPT_MAPPING.md`) and your
specialty's procedures. The CPT mapping is a living reference: every time Claude confirms a
new code with you, it appends it so the next person has it.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| Claude says it can't control the browser | Make sure the Claude for Chrome extension is installed/enabled, then restart Claude Code. |
| An attending isn't found in the dropdown | Spelling must match ACGME exactly (e.g. "Maher" not "Mahar"). Claude will show you the options. |
| A CPT code isn't found | Claude will search ACGME's list with you and remember the right one. |
| The form won't submit | A required field (red asterisk) is empty — Claude will find it. |
| You got logged out of ACGME | Log back in; Claude resumes from where it left off (tracked by the `Uploaded` column). |

---

*Questions or a procedure that needs a new CPT mapping? Open an issue or just tell Claude —
it'll update the reference.*

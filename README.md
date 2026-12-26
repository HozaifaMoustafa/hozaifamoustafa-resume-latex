# LaTeX Resume Template

A clean, professional LaTeX resume template. Fork this repo and build your own resume in minutes.

---

## Preview

![Resume Preview](hozaifamoustafa_resume_preview.png)

See [`hozaifamoustafa_resume.pdf`](hozaifamoustafa_resume.pdf) for the full PDF, and [`hozaifamoustafa_resume_instructor.pdf`](hozaifamoustafa_resume_instructor.pdf) for the instructor version, and [`hozaifamoustafa_resume_managerial.pdf`](hozaifamoustafa_resume_managerial.pdf) for the managerial version.

---

## Getting Started

### 1. Fork or Clone

```bash
git clone https://github.com/HozaifaMoustafa/hozaifamoustafa-resume-latex.git
cd hozaifamoustafa-resume-latex
```

### 2. Install LaTeX

- **Windows:** [MiKTeX](https://miktex.org/) or [TinyTeX](https://yihui.org/tinytex/)
- **macOS:** [MacTeX](https://www.tug.org/mactex/)
- **Linux:** `sudo apt install texlive-full`

### 3. Edit the Template

Put your name and contact details in [`resume-preamble.tex`](resume-preamble.tex) (the `\resumeHeading` command), then open [`hozaifamoustafa_resume.tex`](hozaifamoustafa_resume.tex) and replace the content with your own:

- Education
- Work experience
- Skills
- Projects

### One resume per kind of role

A general resume reads as nobody's first choice. This repo keeps one version per kind of role. They share the layout and heading in `resume-preamble.tex`, and each file tells one story:

| File | For |
|---|---|
| `hozaifamoustafa_resume.tex` | Technical roles: data science, data engineering, AI |
| `hozaifamoustafa_resume_instructor.tex` | Teaching roles: teaching experience first, industry work as support |
| `hozaifamoustafa_resume_managerial.tex` | Operations and management roles: running teams, meetings and processes |

To add another, copy one of them, keep `\input{resume-preamble}` at the top, and reorder or rewrite the sections for that role. Experience can appear in more than one version, framed for each reader. Keep each version to one page if you have under 3 years of experience (see the guide, section 2).

### 4. Compile

```bash
pdflatex hozaifamoustafa_resume.tex
pdflatex hozaifamoustafa_resume_instructor.tex
pdflatex hozaifamoustafa_resume_managerial.tex
```

Each one generates a PDF with the same name. On Overleaf, upload `resume-preamble.tex` together with the version you compile.

---

## Using with a Coding Agent

This repo is wired for coding agents (Claude Code, Cursor, Copilot, etc.) via `CLAUDE.md`. Once you open the repo in your agent, two commands work out of the box:

### Build your resume

Tell your agent:
> "Help me build my resume. I'm applying for [role]. Here's the posting: [URL or pasted text]"

The agent will:
1. Read the HR guide and the `.tex` template
2. **Interview you** in short rounds: the exact target role and posting, your background, then each job and project until every bullet has an action and a measurable result
3. **Tailor to the job**: extract the posting's must-haves and exact keywords and map them to your experience. With no posting, it can search current postings for the role and tailor to the recurring requirements
4. Apply the section ordering and writing rules (no "I", active voice, bold only for key metrics and keywords)
5. Edit the `.tex` file directly — no manual LaTeX required

**Nothing imagined slips through.** If the agent drafts a phrasing or estimates a number you did not give it, it wraps it in `\verify{...}`, which prints in **red** in the PDF, and lists it for you to confirm. Confirm or fix every red item before you send the resume.

**Have an old resume as a PDF?** Give it to the agent. It renders the pages to images and reads those, since text extracted from PDFs often loses the layout.

### Find your technical gaps

Tell your agent:
> "What am I missing on my resume?"

The agent will:
1. Read your current Projects and Skills sections
2. Compare them against the proof points required for your target role
3. Recommend one specific project to build — with a name, tech stack, scope, and what the deliverable should look like

For a standalone prompt you can paste into any LLM (ChatGPT, Gemini, etc.), see [`gap_analysis_prompt.md`](gap_analysis_prompt.md).

---

## Resume Best Practices Guide

Before editing the template, read [`RESUME_GUIDE.md`](RESUME_GUIDE.md) — it covers:

- **Section ordering logic** based on your background (student vs. experienced, relevant vs. unrelated degree)
- ATS compatibility tips
- How to quantify achievements
- Common mistakes that cost interviews
- Tailoring your resume per application

---

## Project Structure

```
.
├── resume-preamble.tex                  # Shared layout and heading (name, contact links)
├── hozaifamoustafa_resume.tex           # Technical resume (main)
├── hozaifamoustafa_resume.pdf           # Compiled output
├── hozaifamoustafa_resume_instructor.tex # Instructor resume
├── hozaifamoustafa_resume_instructor.pdf # Compiled output
├── hozaifamoustafa_resume_preview.png   # README preview image
├── RESUME_GUIDE.md      # HR-informed guide: structure, ATS, gap analysis
├── gap_analysis_prompt.md               # Prompt template: "what am I missing?"
├── CLAUDE.md            # Coding agent instructions (both resume workflows)
├── LICENSE              # MIT License
└── README.md            # This file
```

---

## Why No Dates in Filenames?

**You do not need to rename files with dates** (e.g., `Resume_Jan2026.tex`, `Resume_Jun2026.tex`).

Git already tracks every change automatically:

```bash
# See full history of your resume
git log -- hozaifamoustafa_resume.tex

# See what changed in a specific commit
git show <commit-hash>

# Tag a milestone version (e.g., before a job application)
git tag v2026.06.22
git push origin v2026.06.22
```

Using dated filenames:
- Creates clutter
- Makes it harder for others to use as a template
- Defeats the purpose of version control

Keep one stable filename (`hozaifamoustafa_resume.tex`) and let Git handle the history.

---

## License

[MIT](LICENSE) - Feel free to use, modify, and share.

<div align="center">

<picture>
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.png">
  <img src="assets/banner-dark.png" alt="LaTeX Resume Template. An agent that interviews you before it writes a line." width="100%">
</picture>

<br>

<a href="https://github.com/HozaifaMoustafa/hozaifamoustafa-resume-latex/stargazers"><img src="https://img.shields.io/github/stars/HozaifaMoustafa/hozaifamoustafa-resume-latex?style=flat-square&labelColor=13162e&color=2f62b8" alt="Stars"></a>
<a href="https://github.com/HozaifaMoustafa/hozaifamoustafa-resume-latex/forks"><img src="https://img.shields.io/github/forks/HozaifaMoustafa/hozaifamoustafa-resume-latex?style=flat-square&labelColor=13162e&color=2f62b8" alt="Forks"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-2f62b8?style=flat-square&labelColor=13162e" alt="MIT license"></a>
<a href="https://github.com/HozaifaMoustafa/hozaifamoustafa-resume-latex/issues"><img src="https://img.shields.io/badge/feedback-welcome-2f62b8?style=flat-square&labelColor=13162e" alt="Feedback welcome"></a>

**Fork it, open it with your coding agent, and answer its questions. You get a clean, one-page LaTeX resume.**

[Quick start](#quick-start) · [What the agent does](#what-the-agent-does) · [The guide](RESUME_GUIDE.md) · [Find your gaps](#find-your-technical-gaps)

</div>

<picture>
  <source media="(prefers-color-scheme: light)" srcset="assets/before-after-light.png">
  <img src="assets/before-after-dark.png" alt="Before: I was responsible for the weekly reports. After: Automated weekly reports with Python, cutting the time by 70%, with the guessed number in red." width="100%">
</picture>

## What the agent does

| | Step | What happens |
|:-:|---|---|
| **1** | **Interviews you** | Asks in short rounds until every bullet has an action and a measurable result. Vague answers get a follow-up question. |
| **2** | **Tailors to one job** | Give it the posting. It pulls out the must-haves and exact keywords, then shows what you have and what is missing. No posting? It can search current ones for the role. |
| **3** | **Writes the resume** | No "I", active voice, bold only for key numbers and keywords. It edits the `.tex` for you. |
| **4** | **Marks its guesses in red** | Any number or phrase you did not give it is wrapped in `\verify{...}` and prints in red until you confirm it. |

> [!IMPORTANT]
> Confirm or fix every red item before you send the resume. You will be asked about it in the interview.

## Quick start

**1. Fork or clone**

```bash
git clone https://github.com/HozaifaMoustafa/hozaifamoustafa-resume-latex.git
cd hozaifamoustafa-resume-latex
```

**2. Open it with your coding agent** (Claude Code, Cursor, Copilot and others) and say:

```text
Help me build my resume. I'm applying for [role]. Here's the posting: [URL or pasted text]
```

**3. Compile**

```bash
pdflatex hozaifamoustafa_resume.tex
```

<details>
<summary><b>Need to install LaTeX?</b></summary>

- **Windows:** [MiKTeX](https://miktex.org/) or [TinyTeX](https://yihui.org/tinytex/)
- **macOS:** [MacTeX](https://www.tug.org/mactex/)
- **Linux:** `sudo apt install texlive-full`
- **No install:** use [Overleaf](https://www.overleaf.com/). Upload `resume-preamble.tex` together with the version you compile.

</details>

<details>
<summary><b>Prefer to edit it by hand?</b></summary>

Put your name and contact details in [`resume-preamble.tex`](resume-preamble.tex) (the `\resumeHeading` command), then open [`hozaifamoustafa_resume.tex`](hozaifamoustafa_resume.tex) and replace the education, experience, skills and projects with your own.

</details>

**Have an old resume as a PDF?** Give it to the agent. It reads the pages as images, since text extracted from PDFs often loses the layout.

## Preview

<div align="center">
<a href="hozaifamoustafa_resume.pdf"><img src="hozaifamoustafa_resume_preview.png" alt="Resume preview" width="70%"></a>
</div>

## One resume per kind of role

A general resume reads as nobody's first choice. This repo keeps one version per kind of role. They share the layout and heading in `resume-preamble.tex`, and each file tells one story:

| File | For |
|---|---|
| `hozaifamoustafa_resume.tex` | Technical roles: data science, data engineering, AI |
| `hozaifamoustafa_resume_instructor.tex` | Teaching roles: teaching experience first, industry work as support |
| `hozaifamoustafa_resume_managerial.tex` | Operations and management roles: running teams, meetings and processes |

To add another, copy one of them, keep `\input{resume-preamble}` at the top, and reorder or rewrite the sections for that role. Experience can appear in more than one version, framed for each reader. Keep each version to one page if you have under 3 years of experience (see the guide, section 2).

## Find your technical gaps

Ask your agent:

```text
What am I missing on my resume?
```

It compares your projects and skills with what your target role expects, then recommends one specific project to build: name, tech stack, scope and what the deliverable should look like.

Not using a coding agent? Paste [`gap_analysis_prompt.md`](gap_analysis_prompt.md) into any LLM.

## The guide

[`RESUME_GUIDE.md`](RESUME_GUIDE.md) is what the agent follows, and it is worth reading on its own:

- **Section order** based on your background (student or experienced, related or unrelated degree)
- **Writing bullets** with numbers, active voice and no "I"
- **ATS compatibility** and common mistakes that cost interviews
- **Tailoring** to one posting

<details>
<summary><b>Project structure</b></summary>

```
.
├── CLAUDE.md                                # Instructions the coding agent follows
├── RESUME_GUIDE.md                          # Structure, writing rules, ATS, gap analysis
├── gap_analysis_prompt.md                   # Prompt for any LLM: "what am I missing?"
├── resume-preamble.tex                      # Shared layout, heading and the \verify marker
├── hozaifamoustafa_resume.tex               # Technical resume (main)
├── hozaifamoustafa_resume_instructor.tex    # Teaching resume
├── hozaifamoustafa_resume_managerial.tex    # Operations and management resume
└── assets/                                  # Images used in this README
```

Each `.tex` resume has its compiled `.pdf` beside it.

</details>

<details>
<summary><b>Why no dates in filenames?</b></summary>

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

</details>

## Feedback

Found something that could be better? [Open an issue](https://github.com/HozaifaMoustafa/hozaifamoustafa-resume-latex/issues) or just send me a message on [LinkedIn](https://www.linkedin.com/in/hozaifamoustafa/). If the template helped you, a star helps others find it.

---

<div align="center">

Layout inspired by [sb2nov/resume](https://github.com/sb2nov/resume) · [MIT](LICENSE) licensed

</div>

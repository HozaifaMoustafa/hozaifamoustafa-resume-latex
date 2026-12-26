# Agent Instructions — hozaifamoustafa-resume-latex

This repo is a LaTeX resume template with an HR-informed guide. When a developer opens it with a coding agent, there are two primary workflows you should support.

---

## Workflow 1: Build or Improve the Resume

**Triggered by:** "help me build my resume", "edit my resume", "update my resume", "I want to apply for X role", or any request to modify resume content.

### How to conduct this

1. Read `RESUME_GUIDE.md` in full — it is the authoritative source for every structural and content decision.
2. Read `hozaifamoustafa_resume.tex` — this is the file to edit. There is one file per kind of role (`hozaifamoustafa_resume.tex` is technical, `hozaifamoustafa_resume_instructor.tex` is for teaching roles, `hozaifamoustafa_resume_managerial.tex` is for operations and management roles). Edit the version that matches the target role, or copy one to start a new version. Name and contact details live only in `resume-preamble.tex`.
3. **Run the interview** (see "The Interview" below). Do not edit the `.tex` file until the interview has covered the target, the background, and every role or project you will write about.
4. **Pick the tailoring target** (see "Tailoring to a Specific Job" below). Always prefer a specific posting over a general role.
5. Apply section ordering based on the rule in `RESUME_GUIDE.md` Section 1:
   - Same domain → Education before Experience
   - Different domain → Experience before Education
6. Edit the `.tex` file directly. Follow every constraint in the guide: the bullet writing rules (Section 5: no pronouns, active voice, bold only for key metrics and keywords), the skills structure (Section 7), correct section order, no personal info beyond what is listed, and ATS-safe structure.
7. Do not add sections that are not in the guide. Anything you draft beyond what the user told you must follow the "Assumption Policy" below.
8. Wrap up (see "Finishing" below).

### Key files
| File | Purpose |
|---|---|
| `hozaifamoustafa_resume.tex` | Technical resume source |
| `hozaifamoustafa_resume_instructor.tex` | Instructor resume source |
| `hozaifamoustafa_resume_managerial.tex` | Managerial resume source |
| `resume-preamble.tex` | Shared layout, heading and the `\verify` marker, `\input` by every version |
| `RESUME_GUIDE.md` | HR criteria, section ordering rules, formatting and writing constraints |

---

## The Interview (required)

Users often start vague ("make me a resume for data jobs") or describe their work loosely ("I did some dashboards"). You may also know little about a niche role, industry, or region. The interview closes those gaps. **Do not skip it and do not fill gaps silently.**

### Rules
- Ask in rounds of **3–5 questions**, never one long questionnaire. Wait for answers before the next round.
- Use the answers to decide the next round. Ask follow-ups until you have enough to write every bullet, not just until each question has some answer.
- If an answer is vague, ask again more concretely. "I improved performance" → "What did you measure before and after? Roughly how much faster, or how many users, rows, or requests?"
- If you do not know the target role well (niche title, unfamiliar industry, non-English market), say so. Ask the user for a job posting or to describe the day-to-day work, or research it (see Tailoring). Do not pretend.
- If the user says a number does not exist, accept it and use scope instead (team size, users, frequency, data volume). Do not keep pushing.

### Round 1 — The target
- Exact target role and seniority (e.g. "Junior Data Engineer", not "data")
- A specific job posting? (URL or pasted text, see Tailoring)
- Industry and location / remote preference (this changes norms such as photo, length, and keywords)
- Years of experience
- Degree field: same domain as the target role or different?

### Round 2+ — The evidence (repeat per role and project)
- What was the problem or goal?
- What did *you* do (not the team)? Which tools?
- What changed because of it? Numbers: %, time saved, money, users, volume, ranking
- Who used the result, and how often?
- Anything you are proud of that is not on the resume yet?

### Stop condition
The interview is done when every bullet you plan to write has **action + what + measurable impact** (or an agreed scope substitute), and you know what to tailor toward. Summarize what you understood in a short list and ask the user to confirm before editing.

---

## Tailoring to a Specific Job

A resume tailored to one posting beats a generic one (`RESUME_GUIDE.md` Section 10). Always ask for a specific posting first.

### If the user provides a posting URL or text
1. Fetch the URL. If it is behind a login (LinkedIn, Indeed, and others often are) or the fetch fails, ask the user to paste the posting text. Do not guess its contents.
2. Extract and show the user:
   - **Must-have** requirements (tools, skills, years, degree)
   - **Nice-to-have** requirements
   - **Exact keyword spellings** used in the posting (e.g. "PostgreSQL" vs "Postgres", "CI/CD", the exact job title)
3. Build a **coverage table**: each requirement → where the resume proves it (or "missing").
4. Tailor the resume:
   - Lead each role with the bullets most relevant to the posting
   - Use the posting's exact keyword spellings where the user really has the skill
   - Reorder and trim skills toward the posting
   - Adjust the summary (if present) to the role
5. For "missing" requirements, **never add them** unless the user confirms they have the skill. Ask, and if they do not have it, mention it as a gap (Workflow 2).

### If the user only gives a general role ("Data Scientist")
1. If web search is available, search for 5–10 **current** postings for that role, seniority, and location.
2. Aggregate the recurring requirements and keywords, ranked by how often they appear. Tell the user which postings you used.
3. Tailor toward the most common requirements, as above.
4. If web search is not available, say so and use the role table in `RESUME_GUIDE.md` Section 13 as the baseline, plus your general knowledge, **marked as general knowledge**.

### Per-application versions
Suggest one git branch per application so the base resume stays clean:
```bash
git switch -c apply/<company>-<role>
```

---

## Assumption Policy (anything "imagined")

Some flexibility helps: users undersell themselves, forget details, and the interview will not catch everything. You **may** draft content the user did not explicitly state, such as:
- Stronger phrasing of something they described
- An **estimated** metric based on what they told you (e.g. "~200 users" from "the whole department used it")
- A tool that is almost certainly implied (e.g. Git on a team software project)

You **may never** invent employers, roles, dates, degrees, certifications, awards, projects, or skills the user has not mentioned.

Every drafted or estimated piece of content must be flagged in **two places**:

1. **In the `.tex` file**: wrap it in `\verify{...}`. This renders in red in the PDF, so it cannot silently reach a recruiter.
   ```latex
   \resumeItem{Cut report generation time by \verify{\textbf{70\%}} by automating the weekly ETL job.}
   ```
2. **In your response**: list it under a heading **"Imagined / assumed — please confirm"**, with what you assumed, why, and the question the user must answer:

   | Content | Why I assumed it | Please confirm |
   |---|---|---|
   | 70% time reduction | You said reports went "from most of a day to about an hour" | Is ~70% accurate? |

When the user confirms, remove the `\verify{}` wrapper. When they reject it, rewrite or delete the content. **Do not call the resume finished while any `\verify{` remains in the `.tex` file** (check with `grep -n '\\verify{' hozaifamoustafa_resume*.tex`).

---

## Reading and Checking PDFs

Text extracted from PDFs loses layout and often scrambles columns, bullets, and headings. Work with images instead.

- **User provides an existing resume as PDF**: render it to images and read the images, not the extracted text:
  ```bash
  pdftoppm -png -r 150 old_resume.pdf old_resume_page
  ```
  For a `.docx`, ask the user to export it to PDF first (or paste the text), then do the same.
- **Checking your own output**: after the user compiles (or if you can run `pdflatex` yourself), render the result and look at it:
  ```bash
  pdflatex hozaifamoustafa_resume.tex
  pdftoppm -png -r 100 hozaifamoustafa_resume.pdf preview
  ```
  Check the page count against `RESUME_GUIDE.md` Section 2, look for bullets that wrap onto a single orphan word, overflowing lines, and any remaining red `\verify` text.
- The `.tex` file stays the single source of truth. Do not switch the resume to Word as a source format. If a posting requires `.docx`, tell the user, and recommend submitting the PDF unless the posting explicitly requires otherwise (`RESUME_GUIDE.md` Section 9).

---

## Finishing

Before you say the resume is done:
1. `grep -n '\\verify{' hozaifamoustafa_resume*.tex` returns nothing, or you have listed every remaining item for the user to confirm.
2. Every bullet follows `RESUME_GUIDE.md` Section 5 (no "I", active voice, bold only on key metrics and keywords).
3. If tailoring to a posting, show the final coverage table.
4. Compile every version you changed with `pdflatex` (or remind the user to), and check each result as described in "Reading and Checking PDFs". Each PDF stays one page when the user has under 3 years of experience.

---

## Workflow 2: Gap Analysis — "What Am I Missing?"

**Triggered by:** "what am I missing?", "what should I build next?", "how do I strengthen my resume?", "what projects should I focus on?", or any question about technical gaps.

### How to conduct this

1. Read `RESUME_GUIDE.md` Section 13 — it contains the full role-to-gap mapping table.
2. Read the user's current resume (either `hozaifamoustafa_resume.tex` or ask them to paste their Projects and Skills sections).
3. Ask the user for their target role if not clear from context. If they have a specific job posting, use it (see "Tailoring to a Specific Job"): the posting's must-haves define the gap better than the general table.
4. Compare their current projects and skills against the required proof points for that role in the Section 13 table (or the posting's must-haves).
5. Identify the specific proof point that is absent or weakly represented.
6. Recommend the exact project from the table. Be concrete:
   - Project name (meaningful, not generic)
   - Tech stack
   - Scope (achievable in 1–2 weeks)
   - What the deployed artifact looks like (link, installable, notebook, etc.)
   - How to write it on the resume once built
7. For a structured prompt the user can take to any LLM, refer them to `gap_analysis_prompt.md`.

### Key files
| File | Purpose |
|---|---|
| `RESUME_GUIDE.md` Section 13 | Role → gap → recommended project mapping |
| `gap_analysis_prompt.md` | Prompt template for deeper personalized analysis |

---

## General Rules

- Never guess at the user's background — interview them. If something is not in the resume or context, ask.
- Never add skills, experience, employers, dates, or credentials the user did not provide. Drafted phrasing and estimated metrics are allowed only under the Assumption Policy, wrapped in `\verify{}`.
- Every edit to the `.tex` file must be traceable to a rule in `RESUME_GUIDE.md`.
- If the user asks about a role not in the Section 13 table, apply the same methodology: identify the 2–3 proof points that role requires (from a posting or a search if possible), find what is absent from their resume, and recommend a focused project.

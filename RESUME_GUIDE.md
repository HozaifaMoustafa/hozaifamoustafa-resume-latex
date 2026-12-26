# Resume Best Practices — An HR-Informed Guide

Practical criteria for writing a resume that passes both ATS filters and human review.
Applies whether you are a student, a career changer, or a seasoned professional.

---

## 1. The First Rule: Section Ordering Depends on Your Background

This is the most common structural mistake people make.

### Is your degree in the same field as the job you're applying for?

```
Yes → Education comes BEFORE Experience
No  → Experience comes BEFORE Education
```

**Why it matters:**  
Recruiters read top-down. If your degree is directly relevant (e.g., Computer Science degree → Software Engineering role), lead with it — it validates everything that follows. If your degree is unrelated (e.g., Economics degree → Data Analyst role), your work history and skills are more convincing proof than your major, so lead with those instead.

### Recommended section order by profile

| Profile | Recommended Order |
|---|---|
| Student / recent grad (relevant degree) | Education → Skills → Projects → Experience |
| Student / recent grad (unrelated degree) | Skills → Projects → Experience → Education |
| Experienced (domain-matched degree) | Experience → Education → Skills |
| Experienced (career changer) | Skills → Experience → Education |
| Experienced (10+ years) | Summary → Experience → Skills → Education |

---

## 2. Length

| Experience Level | Target Length |
|---|---|
| 0–3 years | 1 page — strictly |
| 3–10 years | 1–2 pages |
| 10+ years | 2 pages max |

**Rule:** Every line must justify its existence. If removing it doesn't hurt you, remove it.

---

## 3. Contact Information

Include at the top:
- Full name (larger font)
- Professional email (`firstname.lastname@gmail.com`, not `gamer2003@hotmail.com`)
- Phone number (with country code if applying internationally)
- LinkedIn URL (customized: `linkedin.com/in/firstname-lastname`)
- GitHub / Portfolio (if relevant to the role)
- City and country — **no full street address**

**Do not include:** photo, date of birth, marital status, nationality (unless explicitly required by local norms or the job posting).

---

## 4. Summary / Objective (Optional)

Use only if you have 10+ years of experience or are making a significant career change.

- 2–3 sentences maximum
- Describes who you are, what you bring, and what you are looking for
- Tailored to the specific role — never generic

**Skip it** if you are a student or have under 5 years of experience. The space is better used for actual content.

---

## 5. Experience Section

### Format each role as:

```
Job Title | Company Name | City, Country | Month Year – Month Year
- Achievement or responsibility
- Achievement or responsibility
```

### The quantification rule

Every bullet that can be quantified, should be:

| Weak | Strong |
|---|---|
| Improved system performance | Reduced API response time by 40% by caching query results |
| Managed a team | Led a team of 6 engineers across 3 time zones |
| Built internal tools | Built an internal dashboard used by 200+ employees daily |

**Formula:** `Action verb + what you did + measurable impact`

### Action verbs that signal ownership

Architected, Automated, Built, Cut, Delivered, Designed, Drove, Engineered, Implemented, Increased, Led, Launched, Migrated, Optimized, Reduced, Refactored, Shipped, Solved, Spearheaded

### Rules
- Use **past tense** for previous roles, **present tense** for current role
- 3–5 bullets per role for recent positions; 1–2 for older ones
- Remove roles older than 10–15 years unless directly relevant
- List only the last 2–3 positions if you have many

### Writing style: no pronouns, active voice

Start every bullet with the action verb. Drop the "I" (it is implied on your own resume) and avoid passive constructions that hide who did the work.

| Weak | Strong |
|---|---|
| I increased site traffic by 60% by optimizing SEO | Increased site traffic by **60%** by optimizing **SEO** |
| Was responsible for the data pipeline | Owned the daily **ETL pipeline** processing **2M rows** |
| Reports were automated using Python | Automated weekly reports with **Python**, saving **6 hours** per week |
| Helped with the migration to the cloud | Migrated **12 services** to **AWS** with zero downtime |

### Styling: bold only for key metrics and keywords

Inside bullets, the only styling is **bold**, and only for:
- **Key metrics**: the number that proves impact (`60%`, `2M rows`, `400+ students`)
- **Keywords**: the tools or skills the target job asks for (`SEO`, `Airflow`, `PostgreSQL`)

Rules:
- 1–2 bold phrases per bullet at most. If everything is bold, nothing stands out.
- No italics, underlines, colors, or ALL CAPS inside bullets.
- Bold the same kind of thing consistently across the whole resume.
- Structural styling in the template (bold company and project names, italic job titles and dates) stays as is.

In LaTeX: `\resumeItem{Increased site traffic by \textbf{60\%} by optimizing \textbf{SEO}.}`

---

## 6. Education Section

```
Degree, Major | University Name | City, Country | Year Graduated
GPA: X.X / 4.0  (only include if ≥ 3.3)
Relevant coursework: ... (only include for students with no experience)
```

- Include honors, scholarships, or dean's list if notable
- Drop GPA once you have 3+ years of experience (work history speaks louder)
- Do not list high school once you have a university degree

---

## 7. Skills Section

Split skills into two kinds, and keep the number of groups small.

- **Technical skills**: what the job's tools and methods are. Use **2–3 groups at most** (e.g. Languages, Frameworks & Tools, Platforms). More groups make a short list look thin and slow down scanning.
- **Transferable skills**: what carries over to any role or industry: communication, leadership, teaching, stakeholder management, project management, problem solving. Use one line.

Rules:
- **Do not rate yourself** with stars, bars, or percentages — they are meaningless to reviewers
- List only skills you can defend in an interview
- Mirror the keywords in the job description (ATS optimization)
- **Every transferable skill must be backed by a bullet** in Experience, Projects, or Leadership. "Leadership" alone is a claim; "Led a team of 6..." is proof. If you cannot point to the bullet, drop the skill.

**Example:**
```
Technical
  Languages:            Python, SQL, JavaScript
  Frameworks & Tools:   FastAPI, React, dbt, Git, Docker, Airflow
  Platforms:            AWS (S3, Lambda, Redshift), Azure
Transferable:           Technical teaching, team leadership, stakeholder communication
```

---

## 8. Projects Section

Especially valuable for students and career changers.

```
Project Name | github.com/you/project
- What it does in one sentence
- Tech stack used
- Scale or impact (users, data volume, stars, etc.)
```

- List 2–4 projects max
- Prefer projects with real users, deployed apps, or open-source activity
- Name the project, not just the tech ("Inventory Forecasting System" beats "Python ML Project")

---

## 9. ATS (Applicant Tracking System) Compatibility

Most companies filter resumes through software before a human sees them.

**Pass the filter:**
- Use standard section headings: `Experience`, `Education`, `Skills`, `Projects`
- Avoid tables, columns, text boxes, headers/footers — they confuse parsers
- Submit as PDF unless the job posting specifically asks for `.docx`
- Include exact keywords from the job description (tools, frameworks, job titles)
- Spell out acronyms at least once: `Continuous Integration (CI)`

**This template is ATS-friendly by design.** The LaTeX source uses a single-column layout with clean section headings.

---

## 10. Tailoring vs. Generic Resumes

A single generic resume sent to 100 companies will underperform a tailored resume sent to 10.

Optimize for **one specific posting**, not for a job title in general. "Data Scientist" at a bank, a startup, and a research lab are three different resumes.

For each application:
1. Read the job description carefully and split it into **must-haves** and **nice-to-haves**
2. Note the **exact spellings** of tools and titles ("PostgreSQL" vs "Postgres", "Machine Learning Engineer" vs "ML Engineer") and use them where they are true for you
3. Make a quick coverage check: for each must-have, which bullet proves it? Any must-have with no proof is either a reordering problem or a real gap (see Section 13)
4. Add the specific tools/skills they mention (only if you have them)
5. Reorder bullets to lead with the most relevant experience
6. Adjust your title/summary to match the role

**No specific posting yet?** Read 5–10 current postings for the same role, seniority, and location, and tailor to the requirements that keep recurring. That is a much better target than a guess at what the role needs.

This takes 10–15 minutes per application and meaningfully improves your callback rate. Keep each tailored version on its own git branch (e.g. `apply/acme-data-engineer`) so your base resume stays clean.

---

## 11. Common Mistakes That Cost Interviews

| Mistake | Fix |
|---|---|
| Responsibilities without results | Add numbers and outcomes to every bullet |
| Dense walls of text | Max 2 lines per bullet; use white space |
| Outdated or irrelevant jobs | Cut roles older than 10 years or unrelated to the target role |
| Inconsistent formatting | Same date format, font size, and bullet style throughout |
| Typos and grammar errors | Proofread twice; use Grammarly for a final pass |
| Generic objective statement | Remove it or write a targeted 2-sentence summary |
| Emailing a `.tex` or `.docx` | Always export and send as PDF |
| Listing every job you have ever had | Curate: only what is relevant and recent |
| Skills you cannot defend in an interview | Remove them — interviewers will test you |
| "I" and passive voice ("I was responsible for...") | Start with the action verb: "Owned...", "Built..." |
| Bold, italics, and colors scattered through bullets | Bold only the key metric and the target keyword |
| Soft skills listed with no evidence | Back each one with a bullet, or drop it |
| AI-drafted numbers you never checked | Verify every metric before sending; you will be asked about it |

---

## 12. The One-Pass Test

After writing your resume, read it as if you are a recruiter with 8 seconds per page:

1. Does the top third make your value immediately clear?
2. Are achievements quantified?
3. Is the formatting consistent and easy to scan?
4. Are the keywords from the job description present?
5. Is every word earning its space?

If you hesitate on any of these, revise before sending.

---

## 13. What Am I Missing? — Technical Gap Analysis

Most resumes fail not because of formatting, but because they lack **proof** for the target role. This section helps you identify the gap and close it with a single well-chosen project.

**The core insight:** Recruiters hire for proof, not potential. "Missing" = no evidence on your resume that you can handle the core challenge of the role you are applying for.

---

### Step 1 — Identify your target role

Pick the closest match from this list:
Data Engineer · ML/AI Engineer · Backend Engineer · Full-Stack Engineer · Data Scientist · DevOps/Cloud Engineer · Frontend Engineer · Mobile Engineer

---

### Step 2 — Find your gap

For each row, check whether a recruiter scanning your Projects and Skills sections in 8 seconds can see clear evidence of each required proof point. If not — that is your gap.

| Target Role | Required Proof Points | Most Common Gap | Recommended Project to Build |
|---|---|---|---|
| Data Engineer | Pipeline orchestration, data modeling, cloud storage | No end-to-end pipeline | ETL pipeline: public dataset → Airflow/dbt → Postgres or BigQuery, deployed on cloud |
| ML / AI Engineer | Trained + deployed model, monitoring, retraining | No production code | FastAPI serving a trained model + drift monitoring dashboard |
| Backend Engineer | API design, auth, caching, scale | No real-world scale proof | REST API with JWT auth, Redis cache, rate limiting, Dockerized |
| Full-Stack Engineer | Working product with DB + UI | No deployed app | Full-stack CRUD app: React + backend API + DB, deployed on Vercel/Railway |
| Data Scientist | EDA → model → insight communication | No reproducible notebook | End-to-end analysis: raw data → cleaned → model → findings in a readable notebook or dashboard |
| DevOps / Cloud Engineer | CI/CD pipeline, IaC, monitoring | No infrastructure-as-code | Terraform-provisioned infra + GitHub Actions CI/CD + CloudWatch or Grafana alerts |
| Frontend Engineer | Live product or component library | No live deployment | Portfolio site or component library deployed with accessibility and responsive design |
| Mobile Engineer | Published or installable app | No real device testing | App on TestFlight or APK with crash reporting wired |

---

### Step 3 — Build it right

One focused project that directly demonstrates the missing proof point is worth more than three vague ones.

When building it:
- Scope it to 1–2 weeks of focused work
- Deploy it — a live link or installable artifact is proof, a local repo is not
- Document it: one-sentence description, tech stack, and a measurable outcome
- Name it clearly on your resume ("Retail Sales Forecast Pipeline", not "Python Project")

---

### Step 4 — For a personalized analysis

The table above covers the most common gaps by role. For a deeper, personalized answer based on your actual resume content, use the `gap_analysis_prompt.md` file in this repo — fill it in and send it to any LLM.

---



These criteria are derived from publicly available HR research, ATS documentation, and hiring manager guides including:

- SHRM (Society for Human Resource Management) resume guidelines
- Greenhouse and Lever ATS parsing documentation
- Harvard OCS Resume & Cover Letter Guide
- LinkedIn Talent Insights hiring trend data

---

*This guide lives in the [hozaifamoustafa-resume-latex](https://github.com/HozaifaMoustafa/hozaifamoustafa-resume-latex) repository. Fork the template, follow the guide, ship a better resume.*

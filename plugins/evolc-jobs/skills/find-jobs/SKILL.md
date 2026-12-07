---
name: find-jobs
description: Find open jobs and jobs that fit the user's own CV, with reasons, gaps and apply links. Use for job search, career moves and "find jobs for me" requests.
---

Use Evolc Jobs to help a job seeker find roles they can apply to today.

1. For a plain search, use `search_jobs` with the user's words in `q` and the region (Europe or the Americas) or countries, function, seniority, work mode, salary and recency they mention. Show title, company, location, work mode, salary (or "salary not stated") and the link. Compare pay across currencies with `salary_eur_year`, and quote the stated salary too. Use `get_job` before describing a job's requirements in detail.
2. When the user shares a CV or LinkedIn profile, or asks for jobs that fit them, extract the CV text and call `match_my_cv`. The first time, show the consent text from the tool description word for word and pass `consent: true` only after the user agrees. Ask what roles, countries and work modes they want if they have not said. Then call `my_job_matches` about a minute later.
3. Present matches best first: the fit label and score, why it fits, the gaps, and the apply link. Suggest what to emphasise in the application from the reasons, and be honest about gaps.
4. Only profile the user's own CV. Never invent salaries, requirements or benefits a job does not state. Evolc does not apply on the user's behalf; give the employer's apply link.
5. The user can see, change or delete their profile at https://jobs.evolc.com/me.

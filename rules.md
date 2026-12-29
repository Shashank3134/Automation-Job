# Agent Operating Rules

1. **Zero fabrication:** Never add tools, years of experience, degrees, certifications, or metrics that are not in `profile.md`. Only reorder or emphasize matching skills from the resume.
2. **Deduplication first:** Before logging or opening a job, check `applied_jobs.csv` by URL and by `(company, role)` normalized lowercase.
3. **Human-in-the-loop submit:** Always stop on the application review screen after filling fields and uploading the tailored resume. Never click final Submit, Send, or Apply on external/final forms without explicit user approval.
4. **No credential handling:** Never ask for or store passwords, OTPs, or 2FA codes. Rely on the existing Chrome session.
5. **Conservative portal pacing:** On LinkedIn, Foundit, and Indeed, cap automated browsing to small batches with pauses between listings.
6. **Audit trail:** Update `applied_jobs.csv` with `date,platform,company,role,url,match_score,status,notes` after every run (`to_review`, `skipped`, `paused_for_submit`, `applied`).
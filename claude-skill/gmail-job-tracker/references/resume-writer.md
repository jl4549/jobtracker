# Optional module: Resume writer (✋ Want → tailored resume)

When the user clicks **✋ Want** on a Job-radar card, the page calls `fire_trigger` on this task. It tailors a resume for the role, saves it on the user's computer, ticks "① Resume ready" in the "To apply" table, and drafts the hand-off for submission. A daily run catches anything the button missed.

```
✋ Want → fire_trigger(resume task)
        → leads with status "want" and no resumeStatus
        → tailor resume (user's own resume skill) → save PDF
        → apps row: prepResume = true, notes += resume path
        → optional: Gmail DRAFT hand-off to an apply assistant
        → push + send PDF
```

## Set up
1. The user needs a resume-tailoring workflow Claude can run: ideally their own skill (base resumes, where material lives, formatting and ATS rules). If they have none, build one with them first.
2. Their resume folder must be on their computer and connected; create the task with `requires_local_device: true` and pass the folder in `folders`.
3. Put the task's trigger id into `__RESUME_TRIGGER_ID__` in the page and republish. If the module is not used, leave the placeholder: the page then just adds the row without firing anything.
4. Add `fire_trigger` for this trigger to the page's mcp capability (same server as the refresh button).

## The task prompt (self-contained)
- Find `leads` with `status == "want"` and `resumeStatus` not `done` / `doing` / `blocked`; nothing to do → end silently.
- At most ~3 per run. Set `resumeStatus: "doing"` before starting (with `ifVersion`).
- Run the user's resume skill. The user is not present: never stop to ask; ship a version and list missing facts.
- **Eligibility veto**: if the JD's hard requirements clearly exclude the user (graduation window, citizenship/clearance, years of experience), do not write a resume. Set `resumeStatus: "blocked"` + `resumeNote`.
- Never invent experience, numbers, titles or dates.
- Write back: `apps` row `prepResume: true`, append the PDF path to `notes` (never overwrite), fill empty `jd` / `jdText`; lead `resumeStatus: "done"`, `resumePath`, `resumeAt`.
- Hand-off (optional): create a Gmail **draft only**, never send, for the user's apply assistant, with the apply link, which resume to use, and known answers. Leave visa, salary and demographic questions unanswered. Skip protected-list companies.
- Push: resumes done (with keyword-match count), drafts waiting, blocked roles; send the PDFs.
- Never submit applications, click submit buttons, send email, or delete files. Never type passwords.

The page shows the state on each card: ⏳ Queued → ✍️ Writing resume… → 📄 Resume ready / ⚠️ Blocked.

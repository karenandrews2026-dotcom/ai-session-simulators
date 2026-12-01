# Phased build prompt (for vibe coding tools)

Copy the prompt below into your coding tool (Claude Code, Antigravity, opencode, and others). Fill in the two parts in [brackets].

```
Task: [describe what you want built or changed]
Done means: [what "finished" looks like to me]

Work in Phase 0 (prerequisites), then 5 gated phases (Phase 1 to Phase 5).

Phase 0: Prerequisites
- Look through this folder and tell me in plain words what is already here.
- List what you need first (tools, files, accounts, access).
- Check this folder is a Git repository. If it isn't, ask me before setting one up.
- Ask me every question you are unsure about, all in one list.
- Propose Phases 1 to 5: what each phase builds, and how we will check it.
- Stop and wait for my answers and approval. Don't write any code yet.

For each of Phases 1 to 5:
- Do only that phase's work.
- Run real checks or tests that show it works, and show me the results. Don't just tell me it passed.
- Give me something I can look at (a file, a screenshot, a demo, or a short summary), and tell me how to check it myself.
- Stop and wait for my feedback. Move to the next phase only when the checks pass AND I say "approved".
- If a check fails, fix it and run it again. Never skip a check or weaken it.
- Once I approve the phase, make a Git commit with a clear message like "Phase 2: <what was built>". This is our checkpoint, so we can go back to it if a later phase breaks something. Don't push to GitHub unless I ask.

Tracking:
- Create plans/[task-name].md and keep it up to date with each phase's status (not started, in progress, waiting for review, approved), the checks and their results, the commit for each approved phase, my feedback, and any open questions.
- If you are unsure about something, ask me. Don't guess.
```

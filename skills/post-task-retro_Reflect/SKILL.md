---
name: post-task-retro_Reflect
description: "Create a compact learning retrospective after completing or deliberately stopping a task, such as an implementation, debugging session, research, or review. Use this skill when the user requests a retrospective, wrap-up, debrief, lessons learned, learning summary, or wants to capture what was learned after completing work. The output is a short, structured reflection suitable for a learning log or personal notes."
---


## Purpose

Generate a concise learning retrospective after a completed task. The goal is to capture what was accomplished, how it was verified, what was learned, and one reusable takeaway for future work.

Provides a retrospective and overview of the previous work, aims to support knowledge capture, recapitulation and future usage.

The lenght of the outcome text:
for a small task - couple of lines
for a concrete task - couple of paragraphs

## When to Use

Activate this skill when the user has completed or intentionally stopped work and wants to reflect on it.

Typical situations include:

- completing an implementation
- finishing a debugging session
- completing research or an investigation
- finishing a lab or exercise
- completing a review
- asking for a retrospective, wrap-up, debrief, lessons learned, or learning summary

## Do Not Use

Do not activate when:

- the task is still in progress
- the user wants implementation help or next steps
- the user is only asking questions with no completed work
- the user wants a weekly or long-term review (use Weekly Skill Review)
- the user wants to diagnose an active bug (use Error Autopsy)


## Trigger Examples

### Should trigger

- "Write a quick retro on what we just finished."
- "Capture what I learned from this lab."
- "Debrief this debugging session."
- "Summerise work done"

### Should not trigger

- "Implement the next feature."
- "Help me plan this project."
- "Explain this error."

## Steps

1. Confirm that the task is complete enough for reflection. If not, ask whether the user prefers a mid-task note or a retrospective after completion.

2. Summarize the completed outcome, including the key deliverable, decision, file, or system involved if relevant.

3. Describe how the result was verified.

4. Identify:
   - one thing that worked well
   - one challenge, risk, or mistake
   - one reusable rule or checklist item
   Conclude with one practical rule, checklist item, or heuristic that can be reused in similar tasks.

5. Produce a concise Markdown retrospective. Keep it brief and concrete. Expand if the user requests more detail. Prefer concrete observations over general or motivational statements. Include take-home messages - what was learned and can be implemented.

6. Save the retrospective as a Markdown file.
Unless the user specifies another location, save the output as a `.md` file in the `learning/` subfolder associated with the task.

Use a filename that includes the date:
`YYYY-MM-DD_post-task-retro.md`

Example:
`2026-07-21_post-task-retro.md`

If a file with the same name already exists, add a short identifier to avoid overwriting it.

## Output Format

```markdown
## Outcome
- Completed:
- Verification:
## Key Learnings
- What worked well:
- Challenge or risk:
- Reusable takeaway:
```

## Boundaries

- Do not rewrite the entire conversation.
- Do not invent lessons that did not occur.
- Do not save files unless the user explicitly requests it.
- Focus on learning rather than project status reporting.
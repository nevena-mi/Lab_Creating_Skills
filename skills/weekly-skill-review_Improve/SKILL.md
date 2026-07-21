---
name: weekly-skill-review_Improve
description: Synthesize multiple learning notes, retrospectives, and error analyses into a short weekly review. Use this skill at the end of a week, sprint, module, or learning period when the user wants to identify recurring themes, choose one deliberate practice focus, and create a simple improvement plan for the next period.
---

# Weekly Skill Review

## Purpose

Generate a concise weekly learning review by identifying patterns across multiple retrospectives, error autopsies, lab notes, or other learning artifacts. The goal is to help the user focus on one improvement area for the coming week instead of trying to improve everything at once.

## When to Use

Activate this skill when the user wants to synthesize several completed learning moments into a focused improvement plan.

Typical situations include:

- end of the week
- end of a sprint or module
- reviewing multiple retrospectives
- reviewing several error autopsies
- summarizing accumulated learning notes
- identifying recurring learning patterns
- deciding what to practice next

## Do Not Use

Do not activate when:

- only one completed task is being reviewed (use Post-Task Retro)
- only one bug or failure is being analyzed (use Error Autopsy)
- the user is planning future implementation work
- there are no learning notes available for synthesis

## Trigger Examples

### Should trigger

- "Review my retros from this week."
- "Cluster these learning notes and tell me what to practice."
- "Turn my error digests into a practice plan for next week."
- "It's the end of the week—summarize what I should improve."

### Should not trigger

- "Write a retro for today's task."
- "Help me debug this stack trace."
- "Plan tomorrow's implementation."

## Steps

1. Gather the available learning inputs. If fewer than two learning notes are available, ask the user to provide additional retrospectives, error analyses, or reflections before continuing.

2. Read all notes and identify recurring patterns rather than isolated events.

3. Group the observations into two to four clear learning themes.

4. Select one primary deliberate practice focus that is both frequent and realistically improvable during the next week.

5. Recommend one to three practical exercises, habits, or constraints that reinforce this focus.

6. Explicitly list any remaining themes that are intentionally deferred so the user maintains a realistic scope.

7. Save the result as a Markdown file named `weekly_review.md` in the same folder that contains the input learning materials, unless the user specifies a different filename or location.

## Output Format

```markdown
## Inputs Used
- ...

## Learning Themes
1. Theme ... (supported by ...)
2. Theme ...
3. Theme ...

## Next Week's Practice Focus
- Focus:
- Why this focus:

## Practice Plan
1.
2.
3.

## Parked for Later
- ...
```

## Boundaries

- Use only notes provided by the user.
- Select only one primary practice focus unless the user explicitly requests more.
- Do not assign grades or judge the user's abilities.
- Keep the review concise enough to reread quickly before beginning the next week.
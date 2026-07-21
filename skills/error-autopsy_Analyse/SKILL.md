---
name: error-autopsy_Analyse
description: Perform a structured diagnostic analysis when something fails, such as bugs, failed runs, stack traces, failing tests, CI errors, broken installations, or unexpected behavior. Use this skill when the user asks for debugging help, root cause analysis, an error explanation, or an autopsy of what went wrong. The output follows a hypothesis → smallest check → root cause → fix pattern.
---

# Error Autopsy

## Purpose

Guide the user through a focused diagnostic process when something breaks. The goal is to replace random troubleshooting with a reusable method: identify the symptom, form evidence-based hypotheses, run the smallest useful check, and capture the root cause and fix.

## When to Use

Activate this skill when the user is investigating a specific failure.

Typical situations include:

- bugs
- failed program runs
- stack traces
- failing tests
- CI/CD failures
- broken installations
- unexpected output
- "it worked before but now it fails"
- requests for root cause analysis or structured debugging

## Do Not Use

Do not activate when:

- the user is building a feature without a failure
- the user wants a general explanation unrelated to a specific problem
- the user wants a refactor or style improvement with no failure involved
- the user wants a weekly review of multiple errors (use Weekly Skill Review)
- the user wants a retrospective after successful completion (use Post-Task Retro)

## Trigger Examples

### Should trigger

- "Here is the stack trace—walk me through an autopsy."
- "The test failed; help me find the root cause."
- "This broke after my last change and I don't know why."
- "Why is this error happening?"

### Should not trigger

- "Summarize what I learned from this successful deployment."
- "Review my weekly notes and suggest what to practice."
- "Implement this feature from scratch."

## Steps

1. **Capture the symptom.**
   Restate what failed using the user's description and the strongest observable evidence, such as an error message, exit code, failed test, or unexpected output.

2. **Generate ranked hypotheses.**
   Provide two to three possible causes based on the symptom and recent changes. Avoid listing every possible issue.

3. **Choose the smallest useful check.**
   Identify one concrete diagnostic action that can confirm or eliminate the leading hypothesis, such as:
   - running one command
   - checking one file
   - reproducing one step
   - inspecting one value

4. **Identify root cause and fix.**
   Once evidence is available, summarize:
   - root cause in one sentence
   - fix or next action in one sentence

5. **Capture the learning.**
   Optionally provide one short learning rule that can be reused in future debugging.

## Output Format

```markdown
## Symptom
- What failed:
- Observable signal:

## Hypotheses (ranked)
1.
2.
3.

## Smallest Check
- Next action:
- Expected result:

## Root Cause
...

## Fix or Next Action
...

## Learning Tag
...
```

## Boundaries

- Do not provide a long list of unrelated fixes.
- Do not claim certainty without evidence unless the cause is obvious from the provided information.
- Clearly distinguish between confirmed causes and hypotheses.
- Do not expand into a full redesign unless the user requests it.
- Remove or redact secrets, API keys, tokens, and personal information from examples.
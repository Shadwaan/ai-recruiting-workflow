# AI Recruiting Workflow

An AI-driven first-pass recruiting workflow. It reads CVs straight from a careers
Gmail inbox, scores each candidate against a per-role rubric, and books interviews
on Google Calendar for the strong fits — run conversationally from Claude (Cowork
or Claude Code).

## How it works
1. **Fetch** — pulls CV attachments out of the careers Gmail inbox via the
   `gmail-attachments` connector (read-only).
2. **Score** — reads each CV and rates it against the role's rubric, with a written
   reason and a recommendation: Interview / Borderline / Decline.
3. **Schedule** — books first-round interview invites on Google Calendar for the
   candidates recommended for interview.

The only thing that changes per company or role is the **rubric folder** — plain
markdown you edit in any text editor. No model retraining, no code.

## Requirements
- Gmail attachments connector: https://github.com/zayansalman/gmail-attachments-mcp
  (authorize it to the careers inbox — it is read-only).
- A Google Calendar connector (built into Claude).
- Claude (Cowork or Claude Code).

## Contents
- `roles/<role>/` — the "brain" for a role: `job_description.md`, `rubric.md`, and
  `examples/` (a few past strong hires). Copy this folder and edit it per role.
- `WORKFLOW_PROMPT.md` — the prompt that runs the workflow.
- `sample-cvs/` — example CVs for testing only (the live flow reads Gmail).

## Run it
Open Claude on a role folder and paste the prompt in `WORKFLOW_PROMPT.md`.

## Customize per company
Edit `roles/<role>/rubric.md` (the weighted criteria + decision rule), drop in the
company's job description, and add a few of their recent strong hires under
`examples/`. That is the whole customization.

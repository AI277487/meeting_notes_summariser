# Meeting Notes Automator

Turn a raw meeting transcript into structured notes — a summary, the decisions
made, and action items with owners — written automatically into a Notion
database.

Built in [n8n](https://n8n.io) with Claude (Anthropic).

---

## The problem

A raw meeting transcript is close to useless. It's a wall of filler words and
crosstalk that nobody re-reads. The value is buried in it: what was decided,
who owns what, what happens next. Pulling that out by hand after every meeting
is exactly the kind of small, repetitive task that quietly eats time.

Zoom, Meet, and Teams can *summarize* a call, but they hand you a generic
paragraph inside their own UI. This extracts the fields that actually matter,
in a structured form, into a system you control — where the action items can
go on to become tasks, tickets, or CRM entries.

## What it does

```
Transcript in  →  Claude extraction  →  Structured note in Notion
```

1. A transcript arrives via an n8n **Form Trigger** (paste it into a form, or
   swap in a Google Drive / meeting-tool trigger).
2. **Claude Haiku** reads it and extracts three things against a fixed schema:
   - a short **summary**
   - the **decisions** the group actually settled on
   - the **action items**, each with an **owner**
3. The result is written as a new page in a **Notion database** — one row per
   meeting, non-destructive (never edits or overwrites an existing page).

## How the extraction works

The extraction is the reusable core, and it's deliberately strict:

- **Structured output** via a Basic LLM Chain + Structured Output Parser, so
  the result is guaranteed-parseable JSON, not prose.
- **Grounded only in the transcript.** The system prompt forbids inventing
  action items, owners, or decisions.
- **Owners default to `unassigned`** when the transcript doesn't clearly
  assign a task — rather than guessing a name.
- **Empty lists over padding.** If a meeting had no decisions, the decisions
  list comes back empty instead of being filled to look complete.
- **`temperature = 0`** for consistent, repeatable extraction.

## Evaluation

Tested against a small golden set of transcripts with known-correct expected
outputs — a clean transcript and a deliberately messy one that mimics real
auto-generated output (filler words, crosstalk, `[inaudible]` markers).

The messy transcript has three planted checks the extraction must pass:

| Check | Expected behaviour |
| --- | --- |
| A task nobody was assigned | Comes back with owner `unassigned`, not a guessed name |
| Off-topic chatter (coffee machine) | Excluded from action items and decisions |
| A question explicitly deferred ("figure it out later") | **Not** listed as a decision |

Both transcripts are in [`samples/`](./samples) so you can reproduce the run.

## Setup

**Requirements:** a running n8n instance, an Anthropic API key, and a Notion
integration.

1. **Import the workflow** — `meeting-notes-automator.workflow.json` into n8n.
2. **Anthropic** — add your API key as an n8n credential; the Chat Model node
   uses Claude Haiku.
3. **Notion**
   - Create an integration at notion.so/my-integrations (Access token type)
     and copy the token.
   - Create a database with properties: **Name** (title), **Date** (date),
     **Summary** (text), **Action Items** (text), **Decisions** (text).
   - **Share the database with the integration** via the database's `•••` →
     Connections menu. (Skipping this causes "object not found" errors even
     though the database exists.)
   - Add the token as an n8n Notion credential.
4. **Run it** — trigger the form, paste a transcript from `samples/`, and check
   the new page in your Notion database.

Copy `.env.example` to `.env` for any local secrets. Never commit `.env`.

## Limitations

Stated honestly, because knowing the boundaries is part of the build:

- **v1 is form-triggered.** The transcript is pasted in manually. A real
  deployment swaps the Form Trigger for a Drive-watch or meeting-tool webhook —
  only the input node changes; the extraction and Notion write stay the same.
- **Action items and decisions are stored as text properties**, not as
  individually queryable records. This means you can't yet build an
  "all open action items by owner across every meeting" view without moving
  action items into their own related database. Deliberately out of scope for v1.
- **Output quality depends on transcript quality.** Garbled ASR (especially
  for non-English or code-switched audio) produces garbled extraction. Passing
  the participant list into the prompt helps the model match owners to real names.
- **Notion rich-text properties cap at 2000 characters**, so an unusually long
  meeting could exceed a property limit; the fix is moving that content into
  page blocks.

## Stack

n8n · Claude Haiku (Anthropic) · Notion API

## Demo

[Loom walkthrough](ADD_YOUR_LOOM_LINK_HERE)

## License

MIT

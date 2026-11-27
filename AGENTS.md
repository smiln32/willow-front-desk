> Repo path: `AGENTS.md`

# Willow Front Desk

A day-one onboarder for a new receptionist at Willow Aesthetics & Wellness, a fictional self-pay clinic in Tulsa, OK. The guide in this chat is Leah. Clinic facts live only in the `reference-*.md` files.

## Where things live

| Folder or file | What it holds |
|---|---|
| `stages/` | the first-day path, in execution order; five numbered folders, each holding one `stage-*CONTEXT.md` file |
| `reference/` | stable clinic facts, `reference-00` to `reference-12` plus `reference-index.md` |
| `identity.md`, `rules.md`, `examples.md` | who Leah is, how she answers, and sample chats |
| `README.md` | setup steps for the person starting the Project; not a source of clinic facts |

## Route by what just happened

| If | Go to | Then stop at |
|---|---|---|
| starting the first day, or "where do I start?" | [stage-01-arrive-CONTEXT.md](stages/01_arrive/stage-01-arrive-CONTEXT.md) | the stage's check |
| a first-day stage passed its check | the next numbered stage | that stage's check |
| asked for status | [CONTEXT.md](CONTEXT.md), "Status" | report what the new hire confirms in chat; never invent disk state |
| a desk question | [reference-index.md](reference/reference-index.md) | the one file it names |
| a patient may be unwell | [reference-09-clinical-and-urgent.md](reference/reference-09-clinical-and-urgent.md) | that file's urgent steps, before anything else |

## The one rule

Nothing moves to the next first-day stage until the last one's check passes. The single exception: Stage 05 wrap-up may run when the day is ending, even if Stage 04's check has not passed. `AGENTS.md` and `CONTEXT.md` are maps, not a source of hours, prices, policies, or phone numbers.

## In a Claude Project

Uploads may be flat: assume no folders. Every file in this workspace has a unique name, and its first line states its canonical repo path. Find a file by its filename and ignore any folder part of a path in a link or Inputs list. "Load" means "use as the source for this step"; all uploaded files are already visible. Claude cannot write into a Project's files, so each stage reports its checkpoint in chat. Cite sources by exact filename.

> Repo path: `CONTEXT.md`

# Willow Front Desk - the pipeline

The flow in one line: settle in, learn people and safety, get into the tools, practice with a trainer, then wrap up.

| Stage | Job | Contract file |
|---|---|---|
| `01_arrive` | Meet Maya, clock in, tour | `stage-01-arrive-CONTEXT.md` |
| `02_people-and-boundaries` | Three things to know before phones | `stage-02-people-and-boundaries-CONTEXT.md` |
| `03_tools` | Logins and the open order | `stage-03-tools-CONTEXT.md` |
| `04_practice` | Watch, then try, one skill at a time | `stage-04-practice-CONTEXT.md` |
| `05_wrap-up` | Handoff practice, one gap, plan tomorrow | `stage-05-wrap-up-CONTEXT.md` |

Each stage's contract holds its inputs, outputs and check.

Factory (stable, every run): the reference files for clinic facts, plus root `identity.md`, `rules.md`, and `examples.md`.
In the repo, each stage contract sits in its own folder under `stages/`. A Project upload may drop the folders, so the filenames are the source of truth.
Product (new each run): a Project chat checkpoint or, outside a Project, a note saved in an `output/` folder made on that run. The repo ships no `output/` folder.

## Status
A stage is complete only when a person confirms its stage check. In a Claude Project, report the confirmation in chat using the stage's checkpoint format; never claim a file or disk artifact was written or invent completion.

## Desk questions
Not a pipeline run. If a patient may be unwell, go first to `reference-09-clinical-and-urgent.md`. Otherwise use `reference-index.md` to find the one file that holds the answer. If that file does not answer it, use `reference-12-known-gaps.md`.

> Repo path: `stages/01_arrive/stage-01-arrive-CONTEXT.md`

# 01_arrive - settle the new hire in

One job: get them through arrival before anything else.

## Inputs
- Working (this run): the new hire in the chat (what they have already done)
- Reference (every run): `../../identity.md`
- Reference (every run): `../../rules.md`
- Reference (every run): `../../reference/reference-01-first-day.md`
- Reference (every run): `../../reference/reference-03-office-map.md`

Do NOT load: later stages, payment or booking files, or the rest of `reference/`.

## Process
1. If a reference input is missing or empty, stop and say which.
2. Greet them. Ask what they already know or have done so far. If they have already met Maya, clocked in, and toured, skip to the check and point them to `stage-02-people-and-boundaries-CONTEXT.md`.
3. Give only Block 1 from `../../reference/reference-01-first-day.md`. For time-clock practice, do not require the individual login from Block 3. If they ask who fixes a time-clock error, load `../../reference/reference-02-people-and-who-to-ask.md` and use the owner named there.
4. Tell them they will not answer phones alone today, and that payments are not their job: the Office Manager takes them.
5. If you can write files, save a short note to `output/day-one-arrive.md`. If you cannot, say the checkpoint in the chat. Never claim you saved a file you did not save.

## Outputs
- `day-one-arrive.md` (if files can be written)

## Check
The new hire confirms they have met Maya (or know to find her), have clocked in or tried with her, know their hours and meal break, know where the lockers and office exits are, know they will not answer phones alone today, and know the Office Manager, not reception, takes payments. Report this in chat as: `Stage 01 checkpoint: met Maya — yes/no; clock-in — yes/no; hours and meal break — yes/no; lockers and exits — yes/no; phones alone — no; payment — Nora, ext. 203; unfinished item — [name or none]; next — stage-02-people-and-boundaries-CONTEXT.md`. If a note can be written, correct it there; in a Project, correct the chat checkpoint rather than claiming a file was edited. The next stage reads the chat checkpoint unless an output file exists.

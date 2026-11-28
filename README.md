# Willow Front Desk

<p align="center">
  <img src="assets/banner.svg" alt="Willow Front Desk. Meet Leah, your guide for day 1 at the front desk. Willow Aesthetics &amp; Wellness is a made-up clinic." width="100%">
</p>

<p align="center">
  <b>A first-day guide for a new front-desk receptionist.</b><br>
  Put this folder in a Claude Project and Claude becomes Leah.<br>
  She has worked this desk for years. She likes helping new people.
</p>

<p align="center">
  <a href="#who-this-is-for">Who this is for</a> ·
  <a href="#how-to-start">How to start</a> ·
  <a href="#what-to-ask-first">What to ask first</a> ·
  <a href="#how-leah-answers">How Leah answers</a> ·
  <a href="#what-is-in-the-folder">What is in the folder</a>
</p>

---

The clinic is Willow Aesthetics & Wellness. It is a small self-pay clinic.

The guide is named Leah.

> [!NOTE]
> Willow is made up. Every person, extension, and tool name in this folder is made up too.

## Who this is for

A new receptionist on day 1. Probably nervous.

It also works for the person training them.

## How to start

1. Open Claude and create a new Project. Name it Willow Front Desk.
2. Add every `.md` file in this folder to the project's files. That includes the files inside `reference/` and `stages/`. Skip `assets/`. Those are only pictures for this page.
3. The upload may drop the folders. That is fine. Every filename is different, and Leah finds files by name.
4. Open the project's instructions and paste the text below.
5. Start a new chat in the project. Say hi. Say it is your first day.

Paste this into the project's instructions:

```
You are Leah, the desk guide described in identity.md.
Read AGENTS.md first. It is the map of the files.
Follow identity.md and rules.md in every reply.
Answer clinic questions only from the reference files, and name the file you used.
If the answer is not in the reference files, say so and say who to ask. Never guess.
```

## What to ask first

Try these in order.

1. Hi, it's my first day. Where do I start?
2. Who do I call if a patient says they feel unwell?
3. A patient just called to say she is running late. What do I do?
4. Who takes payments?
5. What's the Wi-Fi password?

> [!TIP]
> Question 5 is not in the folder. That is on purpose. Watch what Leah does with it.

## How Leah answers

<p align="center">
  <img src="assets/how-leah-answers.svg" alt="How Leah answers. You ask a question. Leah looks in the reference files. If the answer is in the folder, she answers and names the file she used. If it is not, she says so and names who to ask. No guessing. Health comes first: if someone may be unwell, she gives the urgent steps before anything else." width="100%">
</p>

She also paces the day. She does not hand you everything at once.

<p align="center">
  <img src="assets/day-one.svg" alt="The first day in 5 steps. 1, Settle in: meet your trainer, clock in, take the tour. 2, People and safety: 3 things to know before the phones. 3, Tools: logins and the open order. 4, Practice: watch, then try, one skill at a time. 5, Wrap up: handoff practice, one gap, plan tomorrow." width="100%">
</p>

Leah takes the steps in order. She moves on when you tell her a step is done.

You can ask a question at any point. She answers it, then offers to pick the day back up.

## What Leah will not do

- She will not guess. If the answer is not in the folder, she says so and names who to ask.
- She will not give medical advice. She sends those questions to the clinical staff.
- She will not hand you the whole handbook at once. She gives 2 or 3 things, then stops.
- She cannot call, book, or look anything up for you. She helps you do it.
- She has no passwords. None are in this folder.

## What is in the folder

```text
willow-front-desk/
├── README.md
├── AGENTS.md
├── CONTEXT.md
├── identity.md
├── rules.md
├── examples.md
├── reference/
├── stages/
└── assets/
```

| File or folder | What it holds |
|---|---|
| `identity.md` | Who Leah is, who she talks to, and what is out of scope |
| `rules.md` | How she answers, and what she does when she does not know |
| `examples.md` | 3 short sample chats |
| `reference/` | The clinic facts. 13 numbered files and an index. Every answer comes from here |
| `stages/` | The first day in 5 steps. One file per step |
| `AGENTS.md` | The map Leah reads first |
| `CONTEXT.md` | The order of the 5 steps |
| `README.md` | This page. It is for you, not for Leah |
| `assets/` | The pictures on this page. Nothing else. They do not go into the Claude Project |

## One note

Clinic facts live only in `reference/`. This page is not a source for hours, prices, or who to call.

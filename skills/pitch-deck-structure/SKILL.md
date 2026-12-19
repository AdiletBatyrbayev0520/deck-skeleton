---
name: "pitch-deck-structure"
description: "Use when the user asks to make a presentation, pitch, deck or talk: clarify audience, goal, project stage and evidence first, then structure the deck by stage and audience with proven best practices."
---

# How to organize presentation content

Core principle: **the structure is determined not by a template but by three questions — who is listening, what we want from them, and what we can prove.** The project stage answers "what we can prove", the audience answers "who is listening", the ask answers "what we want".

Communicate with the user in their language (Russian by default).

## How this skill is organized

Read only what the current presentation needs:

- `references/common/` — shared by all stages, always read.
- `references/stages/` — one file per stage. Read **only the file for your stage**.
- `references/audiences/` — one file per audience. Read **only the file for your audience**.

## Process

1. **Clarify the details.** Read `references/common/clarifying-questions.md` and ask the missing questions. Stage unclear → determine it with the decision tree in the same file.
2. **Load the patterns.** Read `references/stages/<stage>.md`:
   - `idea.md` — idea
   - `prototype.md` — work in progress / prototype
   - `mvp.md` — MVP
   - `product.md` — product on the market

   and `references/audiences/<audience>.md`:
   - `investors.md` — investors
   - `thesis.md` — thesis defense / academic committee
   - `hackathon.md` — hackathon judges
   - `client.md` — client
   - `lecture.md` — lecture / teaching

   If the stage and audience structures conflict, the audience sets the slide order and the stage sets the content (what we prove).
3. **Apply the general content rules.** Read `references/common/content-rules.md` (claim or hypothesis, no invented numbers). If the deck has a demo, also read `references/common/demo.md`; if it has metrics, `references/common/metrics.md`.
4. **Check against the anti-patterns.** `references/common/anti-patterns.md`.
5. **Build the deck.** `references/common/build.md`: format, skeleton, speaker notes, glossary at the end.
6. **Final check.** The checklist at the end of `references/common/build.md`. Then go through the slides and speaker notes and list every placeholder with its slide number.
7. **Reply to the user.** Briefly and in this order: what was made, the number of slides and the timing; the "What to fill in before the presentation" block; which of your assumptions to check; what to cut if time is short. Do not retell the slides.

## The "What to fill in before the presentation" block

The main part of the reply: without this data the deck cannot be shown. Mandatory as long as the deck contains placeholders.

**Show it as an interactive form in the chat**, not as plain text, so the user can answer right there. Use the inline widget tool (`show_widget`; first load its `elicitation` guide with `read_me`).

- Place the form right after the result; do not mix it with other advice.
- Write the form in the user's language.
- Cover every placeholder in the deck, in slide order. Start each question with the slide number.
- Each question is specific and can be answered in one line. Split a slide into several questions if it needs different kinds of data.
- Match the field to the answer: buttons with an "Other" option for typical values, a date picker for dates, a text field for amounts, contacts and free answers.
- Suggested values are only options to choose from: never preselect them or put them in the deck without the user's answer.
- If an answer affects the strength of the argument, explain in one sentence why and what minimum is enough.
- Buttons: submit and skip. Never ask for passwords or payment details.

When the answers arrive, add them to the slides and speaker notes, then show what is still empty. If the user skips the form, keep the placeholders and do not show the same form again unless asked.

**No widget tool, or it fails** → give the same questions as a list under a separate heading, one item per slide with the slide number in bold, and offer to send the answers in one message.
# pitch-deck-structure

[Русская версия](README.ru.md) · [MIT](LICENSE)

A Claude Code skill that structures a pitch deck from your stage, audience and evidence — not from a template.

The structure is derived from three answers: **who is listening**, **what you want from them**, and **what you can prove**. Stage answers the third, audience the first, the ask the second. The skill asks for these before writing a single slide.

## Install

As a plugin — two steps. Registering the marketplace does not install the plugin.

```bash
/plugin marketplace add AdiletBatyrbayev0520/Pitch-deck-structure
```

```bash
/plugin install pitch-deck-structure@pitch-deck-structure
```

The form is `plugin-name@marketplace-name`; both are the same word here. Running bare `/plugin` opens the manager if you'd rather install from the list.

Or copy the skill directly — one step, no marketplace:

```bash
git clone https://github.com/AdiletBatyrbayev0520/Pitch-deck-structure.git
cp -r Pitch-deck-structure/skills/pitch-deck-structure ~/.claude/skills/
```

## Usage

Invoke it by name, or just ask for a deck — the description triggers on presentation, pitch, deck and talk requests.

Installed as a plugin, the skill is namespaced `plugin:skill`:

```
/pitch-deck-structure:pitch-deck-structure seed round deck, we have 200 users and 4 paying
```

Copied into `~/.claude/skills/`, it is simply `/pitch-deck-structure`.

The skill then:

1. Asks what's missing — audience, ask, stage, time, evidence (`references/common/clarifying-questions.md`).
2. Loads one stage file and one audience file. Audience sets slide order; stage sets what you prove.
3. Applies content rules — claim or hypothesis, no invented numbers.
4. Checks against anti-patterns, builds the deck with speaker notes and placeholders.
5. Returns a "what to fill in before the presentation" list, keyed by slide number.

## Stage × audience

Rows are what you can prove. Columns are who is listening. The cell is the slide that carries the deck.

| | Investors | Thesis | Hackathon | Client | Lecture |
|---|---|---|---|---|---|
| **Idea** | Problem evidence + ask for validation | Relevance + research gap | Problem in 30s, mockup labeled concept | Their pain, quantified | Framework + one running example |
| **Prototype** | 30–60s video + roadmap to MVP | Method + measurements, with methodology | Video demo + what we built | Pilot proposal, not a sale | Same, worked through live |
| **MVP** | Live demo + pilot users + first unit economics | Prototype results + limits | Live demo of 2–3 user stories | Proof from similar clients + price | — |
| **Product** | Traction chart first, CAC/LTV, scaling ask | Deployment results + practical significance | Demo trimmed to one minute | Savings calculated for this buyer | — |

Risk being removed, by stage: idea → market, prototype → technical, MVP → product, product → scaling.

## Examples

**Investors · MVP** — "Seed round, 200 users, 4 paying."
Problem and solution in one minute → live demo of 2–3 user stories → pilot clients with real quotes → what we learned and changed → first unit economics → ask for going to market. Traction carries it; market sizing stays one slide.

**Thesis · prototype** — "Diploma defense, working prototype."
Relevance → goal and objectives → methods → what already works, on video → what doesn't work yet → results → conclusions, novelty, practical significance. Method correctness carries it; no ask, future work instead.

**Hackathon · 3 minutes** — "Three-minute demo slot."
Problem in 30 seconds → live demo → how it was made → what's next. Five to seven slides maximum. The demo is the deck, and a backup video is mandatory.

**Client · product on market** — "Enterprise sales deck."
Their pain → our answer → proof from similar clients → how it works → savings in their numbers → pricing → next step. Benefit in business language, never technology.

## Anti-patterns it prevents

- A "demo" of something that doesn't exist → an honest mockup labeled concept, plus evidence of the pain.
- A prototype called an MVP → the honest, earlier stage. In doubt between two, pick the earlier one.
- Invented numbers → placeholders and an explicit list of what to fill in.
- Hidden weak spots → a "what doesn't work yet" slide with a plan. The audience finds them anyway.
- No final ask → last slide states the amount or the help, and what it is for.

Full table: `skills/pitch-deck-structure/references/common/anti-patterns.md`.

## Structure

```
skills/pitch-deck-structure/
├── SKILL.md                      process, read first
└── references/
    ├── common/                   always read
    │   ├── clarifying-questions.md   what to ask, decision tree for stage
    │   ├── content-rules.md          claim or hypothesis
    │   ├── demo.md                   live demo and video
    │   ├── metrics.md                how to show numbers
    │   ├── anti-patterns.md          mistake → fix
    │   └── build.md                  format, skeleton, speaker notes, checklist
    ├── stages/                   read one: idea, prototype, mvp, product
    └── audiences/                read one: investors, thesis, hackathon, client, lecture
```

Progressive disclosure: `SKILL.md` plus two reference files is the whole working set for any given deck.

## Contributing

To add an audience, create `references/audiences/<name>.md` and list it in `SKILL.md` step 2. Keep it to five lines:

- **They expect:** what this audience is actually listening for.
- **Order:** the slide sequence, as an arrow chain.
- **Key point:** the one thing that decides the outcome.
- **Ask:** what the last slide requests — or that there is no ask.
- **Prepare / Tip:** optional; the uncomfortable questions or a stage trick.

Stages follow the same shape in `references/stages/`, stating what we prove, the risk being removed, the key slide, the format, the ask, a six-point structure and stage specifics. Keep every file under ~20 lines — these are loaded into context, so length costs.

## Troubleshooting

**`/pit` matches no command.** You added the marketplace but did not install the plugin — `marketplace add` only registers the source. Run `/plugin install pitch-deck-structure@pitch-deck-structure`, then `/reload-plugins`.

**`/reload-plugins` reports plugins you did not expect.** It counts everything loaded, not just this one. Check the install landed with bare `/plugin`.

**The skill loads but never fires on its own.** It triggers on presentation, pitch, deck and talk requests. Ask for a deck in those words, or call it by its namespaced slash command.

## License

MIT. See [LICENSE](LICENSE).

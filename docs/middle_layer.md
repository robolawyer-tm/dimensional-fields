# The vivify process, middle layer

Vivify runs on a fabric of plain files through channels, each one function: two streams of evidence, depth and width, are checked, meet, and are expressed; this page holds each channel in a line or two so the whole can be reloaded at a glance.

- Fabric is the filesystem; Flow is made of channels, and a channel is one function. Channels can be deprecated when irrelevant, and added so that each function is one simple component; code may later be divided to fit the channels
- State says what runs today; Proposed says what should happen to the channel next; neither changes the code by itself

```
Fabric: plain files on disk, sealed where private

Depth:  field channel  →  reading channel  ──┐
                                             ├→  check channel
Width:  survey channel  ─────────────────────┘        ↓
                                              meeting channel (claims against width; the narrative test)
                                                       ↓
                                  ┌────────── findings (tested results)
                                  │                    ↓
                                  │           reference channel (proposed: marked fills for what accounts leave out)
                              now │                    ↓
                                  │           model channel (not built)
                                  │                    ↓  later
                                  └─────────→ expression channel
```

| Channel | Does | State | Proposed |
|---|---|---|---|
| Field | picks accounts by random draw and writes the tellings; where narrative is kept out | built, by hand | keep |
| Reading | operators place each account along the dimensions | built | keep |
| Survey | seals the data, freezes a test before looking, lets out only summary numbers | built | keep |
| Check | blind second reader, round trip, role reversal: what earns its place | built | keep |
| Meeting | sorts what accounts claim against the surveys | partial, by hand | add as its own component |
| Reference | fills what accounts leave out, marked: evidence from other sources, or a ranged estimate from surveys; studies the pattern of absences first | not built | add |
| Model | predicts beneficial outcomes | not built | the goal |
| Expression | reify's prose, the site, the Q&A page | partial | keep and finish |
| Store | files and links readings across cases | built, little used | keep or park |
| Transport | star-bridge, secret-server (phone links over SSH) | irrelevant to vivify | retire |
| Notes | df_note, the inbox, the review ledger | built | keep during the restart |

## Fabric: the filesystem (BUILT)

- Every reading, telling and result is a plain file anyone can open: JSON for data, markdown for text
- Private material is sealed at rest (data_vault) and never leaves the laptop; only summary numbers do
- Lives in: the folders themselves; pillars/FABRIC.md describes it

## Channels of the depth stream

**Field channel: choose and tell the accounts (BUILT by hand; KEEP)**
- Picks public accounts by a seeded random draw from pools fixed in advance, and writes each telling without our own conclusions
- This is where an imposed narrative gets in or is kept out
- Lives in: private_field/family/depth (draw files, canlii_nb.py, fetch scripts, cameos/)

**Reading channel: vivify the accounts (BUILT; KEEP)**
- Turns each telling into a reading: the operators place it along the dimensions, citing its words
- The privacy gate on every model call decides what may leave the laptop
- Lives in: vivify-operators (vivify.py, logos_fused.py, the *_operator.py files); docs/dimensions/

## Channel of the width stream

**Survey channel: test against the many (BUILT; KEEP)**
- Seals the data on arrival, maps its variables, freezes a test before looking, runs it on the laptop, and lets out only summary numbers
- This is the quiet majority: random samples, not the loud layer
- Lives in: data_vault, private_field/family/donors/fusion (freeze.py, grid_*.py), the frozen plans in theory/

## Channels where the streams are judged and meet

**Check channel: is the reading good enough to keep (BUILT; KEEP)**
- A blind second reader (Codex, Gemini) reads without seeing our answer; the round trip rebuilds the account from the reading and shows what was lost; role reversal swaps genders and roles to expose bias
- This is "well-regarded through our own processes": a dimension stays only if it passes here
- Lives in: experiments/round_trip (judge.py), Codex's judge_runner, reify.py, private_field/family/depth/reify_test and role_reversal

**Meeting channel: depth against width (PARTIAL, by hand; ADD as its own component)**
- Each claim an account makes is sorted against the surveys: common, rare but present, contradicted, or invisible
- Where the loud layer and the quiet majority disagree, the loud version is narrative
- Lives in: the cameos' claims field, done by Claude reading; no code of its own yet

## Channels still to come, or partly built

**Reference channel: fill what accounts leave out, marked (NOT BUILT; ADD)**
- Reads cells where a dimension applies and the account gives no basis (`unstated`), and solid data: width surveys, and depth readings that passed check and meeting
- Writes marked fills of two kinds kept apart: evidence (another account or record states it) and estimate (a range of plausible values from population data, with sensitivity ranges, because these gaps are not random)
- Studies the pattern of absences before filling anything; a finding such as a child not heard is never filled, and a voice or a view is never estimated
- Gives the [commitment](commitments.md) to a baseline that fills omissions its place in the flow; that wording changes only when a first estimate is made
- Lives in: nothing yet; the design is not yet published

**Model channel: predict beneficial outcomes (NOT BUILT)**
- The goal since the first pillar document; the tested patterns from width and depth are what it would build on

**Expression channel: back into human words (PARTIAL)**
- Reify turns readings into prose; the site, the findings pages and the LinkedIn drafts carry results out
- Findings come straight here today; answers from the model come later, through the reference and model channels, once they are built
- This is the second place an imposed narrative can get in, after the field channel: a finding told more strongly than it was measured
- The Q&A page: starter suggestions on a web page; a secondary LLM takes the question to the central Claude Code and holds a conversation with it; the answer is judged and returned to the page
- Exists: a private demo page, the relay that lets ChatGPT question Claude, the Codex judge; missing: the public page and the wiring between them
- Lives in: reify.py, publish_repos, private_field/demo, ~/relay

## Channels proposed for review

- **Store channel** (filing readings into categories, indexing, linking across cases): BUILT but little used in the family work; KEEP or park, to decide
- **Transport channels** (star-bridge, secret-server: phone links over SSH): irrelevant to vivify; retire proposed
- **Notes channel** (df_note, the inbox, the review ledger): BUILT this week; KEEP while the restart runs

## Experimental

- Quantum ideas: "bonding as entanglement is holistic": a bond as one shared state, not two people added together; nearest work is quantum cognition (Busemeyer and Bruza), parked as a candidate
- Settle the name first: the conflict operator already uses "entangled" for hidden structural links

<!-- llm: claude-opus-5-5 | 2026-12-10 | dimensional-fields/for_repo/docs/middle_layer.md | from draft/2_editing/80_middle_layer.md on John's word; channel table kept; inbox id, backup path and 'John' asides removed -->
<!-- llm: claude-opus-5-5 | 2026-12-15 | dimensional-fields/for_repo/docs/middle_layer.md | findings-to-expression path drawn (now; reference and model later), reference channel added as proposed and not built (row and section), expression section names the path and the output-end narrative risk; ported from the draft on John's word, 'John' asides and the unpublished design link left out -->

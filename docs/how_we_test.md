# How we test what we bring in

Everything brought into the work, a reading, a measure, a survey result or a new operator, is tested before it is relied on, and each test ranks what it finds on a stated scale.

- The commitments are kept on purpose and not re-tested at every step ([Commitments](commitments.md)); everything built on them is tested here
- Each test answers one question and gives its answer on a fixed scale, so a result can be compared, repeated and challenged

| Test | The question it answers | How it ranks |
|---|---|---|
| Repeat and vote | Is one reading stable, or chance? | three draws, majority kept, the spread recorded (3 of 3, 2 of 3) |
| Blind second reader | Would a different reader, not seeing ours, read it the same? | agreement and kappa (1 = perfect, 0 = chance); a new operator needs about 80% agreement |
| Round trip | What does a reading actually hold? | each kind of detail scored kept, blurred or lost when the account is rebuilt from the reading alone |
| Role reversal | Does the reading react to who someone is rather than what they did? | change after swapping genders and roles, against the change a plain rerun makes |
| Frozen test | Does a pattern hold in survey data? | one comparison fixed before looking decides: holds, reversed, not shown, or too small (fewer than 30); nearby choices shown, never deciding |
| Width against depth | Is what an account claims common, or loud? | each claim sorted common, rare but present, contradicted, or invisible to the surveys |
| Seeded draw | Were the cases chosen fairly? | cases drawn by a recorded seed from lists fixed in advance, never redrawn |

**A new component earns its place in four steps.**

- It is proposed: from published theory, from lived experience in the accounts, or from what the readings keep losing
- It is coded as an operator that cites the account's own words
- A blind second reader agrees with it often enough (reliable), and the round trip shows it carries what it claims (valid); it is kept only with both
- It is recorded in the review ledger as kept, refined or retired; a failure changes or drops it, and the record stays

- So far the readings are made by an AI (Claude) and the second readers are AIs from other companies (Codex, Gemini); no person has yet checked them, and no reading is called a human one

**An example from December 2026: the family map.**

- Proposed because rebuilt accounts kept losing grandparents, step-parents and who moved
- Coded as an operator placing each person in a circle of the child's life, before and after
- A second AI, reading blind, agreed on about nine placements in ten, and the rebuilt accounts stopped losing the wider family

**An example of a failure, the same month: the conflict readings.**

- The conflict operator places an account on its schema, behaviour, window, escalation and counter-force, citing Granovetter, Glasl, Durkheim and Bandura
- A second AI, reading the 27 family accounts blind, agreed only weakly with it, well short of the bar
- One cause was found: it misread a court declining a proposed move; its definitions were revised, and the rerun fixed that case
- Agreement still fell short after the rerun (kappa about 0.6 on behaviour, 0.3 to 0.4 on window and counter-force, near chance on escalation phase), so the conflict dimensions are not kept, and the applications that leaned on them say so

<!-- llm: claude-opus-5-5 | 2026-12-10 | dimensional-fields/for_repo/docs/how_we_test.md | from draft/2_editing/97 on John's word -->
<!-- llm: claude-opus-5-5 | 2026-12-18 | dimensional-fields/for_repo/docs/how_we_test.md | kept step names reliable and valid; failure example: the conflict readings; ported from the draft on John's word -->
<!-- llm: claude-opus-5-5 | 2026-12-18 | dimensional-fields/for_repo/docs/how_we_test.md | correction: the conflict rerun ran on 2026-12-08 (not awaited); after it, kappa about 0.6 behaviour, 0.3-0.4 window and counter-force, near chance on phase (codex_cf_001/after.txt) -->
<!-- llm: claude-opus-5-5 | 2026-12-18 | dimensional-fields/for_repo/docs/how_we_test.md | who reads, ported from the draft on John's word -->

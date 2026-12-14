# How LOGOS acts in the flow

LOGOS acts through operators: the left side reads human structure from the text, the right side works only on what the left recorded, and reify brings the result back into human words.

**The left side (analogic: human structure with evolved morality) is a set of operators that read the raw text.**

- Eight logos operators tag each account: what kind of act it is, whether people cooperate, how meaning is passed on, its emotional field (resonance), who holds authority, what is at stake, the social field and the structure
- The social field uses Dunbar's group sizes and Douglas's grid and group; the family map places each person in a circle of the child's life before and after
- The bond operator records the ties between people and what events did to them
- All eight logos operators can run in one call (logos_fused.py); their values come from pillars/logos/
- How the left side builds its structure: language shapes emotion into word-organized logic, and that logic settles into common sense; this is human thought before any rational reduction

**The right side (digitality: synthesis and codified ethics) works on the coordinates, not on the text.**

- The conflict operator reads the logos coordinates and places the account in a conflict: positioning or escalating, whether a window for harm is open, who reverses a force
- Tension compares what the coordinates predict with what the record confirms
- Claims are checked against a named, written standard such as a statute: codified ethics used as a yardstick
- Frozen tests on survey data belong here: questions fixed before the numbers are seen

**What joins the two is reify, and empathy is not yet an operator.**

- Reify turns the right side's record back into human prose; the round trip shows what survived the journey and what was lost
- Empathy, named in the LOGOS line as the join, has no operator of its own; resonance (the emotional field) is the nearest, and emotion is "present but thin" in LOGOS (pillars/logos/LOGOS_MAP.md)
- The join is an intersection in Kimberlé Crenshaw's sense (1989): where the analogic and the digital overlap, something happens that neither side explains alone, and empathy is what works there; a child's own words in a court decision, lost in every round trip, fell through exactly that overlap

**In the code today, LOGOS runs beside the main flow, not inside it.**

- The main runner, fabric.py, runs four passes: keyword extraction, a structural pass, filing, and tension; it does not call the logos operators
- The logos and conflict operators run as separate steps, as they did on the 27 family accounts
- Whether the main flow should run LOGOS itself is an open question

## References

- Src1, "Human thought is not rational reduction": rational means digital (the right side: analytical, code-like precision); thought means analogic (the left side of LOGOS: language shapes emotion into word-organized logic, then common sense). From the project's founding notes, February 2026, as compressed in a conversation with Perplexity (pillars/AnalogicalSynthesis-IntuitiveOutcomes.md); the same idea opens the left side in pillars/PILLARS_SUMMARY_UPDATE.md
- Crenshaw, K. (1989). Demarginalizing the intersection of race and sex. University of Chicago Legal Forum, 1989(1), 139-167: the intersection that names the join between the two sides

<!-- llm: claude-opus-5-5 | 2026-12-09 | dimensional-fields/for_repo/docs/logos_in_the_flow.md | copied from draft/2_editing/50 for AGENTS.md's Read next link; preamble slot and ledger wording removed -->
<!-- llm: claude-opus-5-5 | 2026-12-10 | dimensional-fields/for_repo/docs/logos_in_the_flow.md | the join as intersection (Crenshaw 1989), on John's word; 'which John names' replaced -->
<!-- llm: claude-opus-5-5 | 2026-12-10 | dimensional-fields/for_repo/docs/logos_in_the_flow.md | left-side chain (language shapes emotion into word-organized logic, then common sense) and References: Src1 reconciled to LOGOS-as-whole, Crenshaw 1989 -->

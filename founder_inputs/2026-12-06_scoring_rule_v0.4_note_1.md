# Scoring rule v0.4 — note 1: the two sentences that follow from design v3 amendment 1 (December 6, 2026)

**Status:** ACCEPTED by the Founder in words on December 6, 2026: "yes", in answer to "do you accept this note as written?". The form (a note read beside v0.4, not a new version and not an edit of v0.4) was the Founder's choice ("okay B") after he asked for, and received, the Systems Engine's recommendation of B. Tier 3. Records only. Nothing is implemented; no arm has run; no model is chosen. No group or block count appears in this file.

**What this is.** A note read beside `founder_inputs/2026-11-26_useful_divergence_scoring_rule_v0.4_CANDIDATE.md` (106 lines, sha256 begins `3d4d3bbc181d`; approved by the Founder on November 26, 2026, commit `fd84f55`). That file is not edited. Where this note and v0.4 differ, this note governs, for the two places below and nowhere else.

**Why.** Design v3 amendment 1 (`founder_inputs/2026-11-27_grouping_design_v3_amendment_1_CANDIDATE_v2.md`, sha256 begins `cec77bd3`) was accepted by the Founder in words on December 6, 2026 (`founder_inputs/2026-12-06_amendment_1_acceptance.md`). Its section 7 names two consequences for scoring rule v0.4 and says no other section changes. This note carries those two and nothing more.

## 1. Section 2, the "Sensitivity block" line

v0.4 reads: "the connected components of "same primary group OR same main driver tag", where each event carries at most one main driver tag for block formation (decision 2); any other driver tags on an event are recorded and never link."

To be read as: "Each retained primary group carries at most one group main tag, or none (amendment 1, A6). Two primary groups are in one sensitivity block if and only if they carry the same group main tag. A primary group with no group main tag is a block by itself. Other driver tags, on events or groups, are recorded and reported and never link (amendment 1, A1)."

The rest of that line is unchanged: `none` is the empty tag set and links nothing; the block is used only to recompute uncertainty (section 7) and is never a unit of weight; the exact block-formation rule is the amendment's to state.

## 2. Section 3, one sentence added

After "Unresolved events and their markets are removed before the freeze." add: "Events with an unresolved driver assignment are removed before the freeze (amendment 1, A4)."

## 3. Noted, not changed

v0.4's header says the rule "depends on two documents not yet written". One of the two, the design v3 amendment, is now written and accepted. The other, the Step 0b lists CANDIDATE v2 with the precedence order, is still not written. The header's "Decisions carried" paragraph and the section 12 change log describe how v0.4 was made and stand as history.

## 4. What does not change

Every other section of v0.4. The margin m = 0.01 (decision note item 10). The eight open points in v0.4 section 11. Step 1 still cannot start until a Step 0b lists file is accepted by the Founder in words.

## 5. Owed

The next full version of the scoring rule (v0.5) folds these two sentences into its text, at which point this note is superseded.

## 6. Words that are the drafter's, not from the amendment

The phrase "To be read as" and the references in brackets. In section 2, the amendment's own sentence is "events with an unresolved driver assignment are removed before the freeze"; only the capital letter and the reference are added. Sections 3, 4 and 5 are the drafter's summary of the two documents.

# Founder alignment review — synthesis (December 6, 2026)

**Status:** Systems Engine synthesis of four answers to the Founder's alignment memo; Tier 3. Saved by Founder decision ("A", to save / do not save / save later from a fresh session, after asking for and hearing a recommendation of A). Nothing here is implemented. No code was written. No group or block count appears in this file. Baseline for the round: repo commit `00e6a25`.

**Files under review (committed `e43bee8`, filed verbatim, byte-for-byte copies of what the Founder pasted):** `founder_inputs/2026-12-06_alignment_review_briefing.md` (sha256 begins `217e0ddf097a`), `…_anthropic.md` (`23c8db64084b`), `…_openai.md` (`d7ff3924ba6d`), `…_google.md` (`366896d9fdc5`), `…_xai.md` (`9d103546ed2c`).

**This was not a cold round, and this is not a clean outside synthesis. Read everything below with these five limits in mind.**
1. The memo carried the Founder's own framing (Founder statement).
2. Claude wrote the baseline the others reviewed, so the Anthropic answer is not independent (Founder statement; the Anthropic answer says the same of itself).
3. The OpenAI answer says it "used Claude's assessment at `00e6a25` as the project baseline", so it leans on Claude as well.
4. No engine opened the dashboard or system map over the web. The OpenAI answer says it "reviewed their local source".
5. The session that wrote this synthesis did not write any of the five filed files, but before it was asked for a synthesis it had (a) read the OpenAI answer, (b) then written its own answer to the memo, which is not filed and was not used here, and (c) fact-checked the OpenAI, Google and xAI answers and told the Founder what it found. It was not a session that came to the answers fresh. The Founder's instruction said "You wrote none of the attached answers"; that is true of the five filed files and not true of the session's history, and the session said so before starting.

---

## 0. Plain-language page

Four AI advisers read the Founder's note. They agree on the big things: finish the Polymarket test; a pass proves one narrow thing; betting profit is not the same as customers paying; start looking at customers in a small way. They disagree on what to do first and on who should do the customer work. One answer (Google's) contains three made-up status details and one suggested trial run that would spoil the test. The Founder then made eleven decisions, listed in section 8.

## 1. Hallucination check

| Engine | Finding |
|---|---|
| Google | Three invented status details inside its mock-up screen: "Step 0: Pool Frozen ✅ commit `a6c2de8`" (Step 0 has not been done; `a6c2de8` is the commit that filed scoring rule v0.3 and the round 5 briefing); "Comm. Agent: UNLOADED (Last run: Nov 29)" (no such date in any record; the manifest says unloaded April 19); "Missing file `lists_v1.json`" (no such file; the lists are a markdown draft). It also calls the lists "Step 1"; in design v3 they are Step 0b and Step 1 is the review packet. |
| Google | Two product descriptions that look out of date against public product pages read by web search on December 6 (not committed evidence): it describes Grok Bot as mainly a chat model, where xAI's pages describe persistent Bots with a cloud computer and scheduled routines; it describes Dot as a New Computer personal assistant. The Founder has since said he meant OpenAI's Dot (section 8, decision 10), so Google's comments on Dot are about a different product. |
| OpenAI | No false statement about the project's records found. Its statement that the dashboard still shows "$10M in realized trading profit" could not be checked. |
| xAI | No false statement about the project's records found. |
| Anthropic | Every repo claim checked holds: decision note items 2 and 6; `intent.md`'s "Not a revenue target"; scoring rule v0.4 sections 1 and 8; the October STOP recommendation; the two self-reading channels of the commercialization agent; Draft-KV's Apache licence. "Text swarm at or below crowd level" rests on small samples (3 and 37 scored markets, ledger December 6 entry). Its Jules and "early beta" statements were not checked. |

**Three recommendations that conflict with rules already signed.** These are not hallucinations, but each reads as if it were allowed.
- Google's first pilot is a "10-event dry-run … on the frozen pool" producing Brier output. Decision note item 10 fixed m "before any arm (S, T, L, D) ran", and scoring rule v0.4 section 9 says there is no calibration slice: the full eligible pool is the confirmatory set. A plumbing check on questions outside the pool would not have this problem.
- Google's "Revise (1 iteration max)" after a near miss, and xAI's "targeted revision of the handoff method". Scoring rule v0.4 section 8 calls a near miss a FAIL and says nothing rescues a primary FAIL.
- Google's "strip out everything non-essential" down to T, L and D. The pass rule also needs S (Gate 2) and BR ("L beats BR"). Google's own pilot later runs all five arms.

## 2. Who answered (as each stated)

| Provider | Product | Model | Reasoning mode |
|---|---|---|---|
| Anthropic | Claude app, cloud workspace and tools | Claude Fable 5.2 (`claude-fable-5-2`) | not visible |
| OpenAI | ChatGPT Work Mode, using Codex | **not visible** | not visible |
| Google | Gemini web/desktop interface | Gemini 3.1 Pro | "Low-latency / minimal thinking mode" |
| xAI | Grok | Grok 4.7 | not visible |

The OpenAI answer names no model. The project's practice since October 25 is that reader identity includes the model. The Founder chose to accept it as filed (section 8, decision 11a).

## 3. What all four agree on

1. Finish the Polymarket test. None says drop it or widen it.
2. A pass shows a forecasting advantage in one setup. It does not show commercial value or that the effect holds elsewhere.
3. The larger claim needs a further test: on new, unresolved or buyer-valued decisions.
4. Trading profit is not revenue, and trading stays out for now.
5. Commercial discovery should start in parallel and stay small.
6. Every $10M figure offered is an illustration resting on unvalidated assumptions.
7. Coordination should be a hybrid: a small runner plus a repo worker, with all reviews tied to one pinned commit.
8. Mission Control needs three visible labels: measured, founder-reported, planned.
9. Shadow Self waits.

## 4. Where they split

| Question | Anthropic | OpenAI | Google | xAI |
|---|---|---|---|---|
| How to finish | Reorder: Mac Mini check and swap test first | As designed, if the feasibility gates clear | "Narrow" it | As designed, no expansion |
| Near miss | Existing stop rules | Existing stop rules | One revision | Revision or stop |
| Who does discovery | The Founder, in conversations | Commercialization Agent | Commercialization Agent | Commercialization Agent |
| Preferred buyer | Fund or corporate risk team | Supplier-disruption triage; evaluation as a service | Funds, reinsurers, pharma | Enterprise decision support or professional services |
| Cheapest test | 10 buyer conversations | 3 buyers | 10 buyers plus a longer-text check | One paid pilot |
| Platform lead | Claude Code plus a Mac runner | Claude Code plus a Mac runner | Claude Code plus a Mac runner | Grok Bot |
| Approve first | Move the swap test forward | A read-only Chief of Staff readiness pilot | Scope freeze, lists "unblock", dry run | Run the benchmark |
| Chief of Staff | Defer | Approve first | Not addressed as a choice | Not addressed as a choice |
| Shadow Self earns time | After the swap test | Once a real handoff exists | After a pass | After a buyer has paid |
| Evaluation harness | The swap script only | The minimum for the benchmark | A minimal version now | After a second experiment |

Anthropic and xAI each named their own vendor's product as lead. Anthropic said so; xAI did not. Three of the four give the Commercialization Agent a deliverable; decision note item 6 says no restoration of that agent, and its two self-reading channels are unfixed (manifest).

## 5. Raised by one engine only

- **Anthropic:** the memo changes the goal the repo records, and that should be settled in writing first. Beating text does not imply beating the market. Latent handoff is public, licensed work (Draft-KV), which bears on any moat. Whoever coordinates should not also count as an independent reviewer.
- **OpenAI:** the models may already know the answers to historical questions (scoring rule v0.4 section 6 partly covers this by excluding markets first seen before the model's cutoff). Track revenue tied to a demonstrated latent advantage separately from total revenue. A material change should send the revised packet to all four reviewers.
- **Google:** give the text arm a larger budget and see whether the gap closes. Anthropic asks a related equal-cost question, so this is closer to two of four. It bears on the unwritten budget rule (v0.4 section 11, point 6).
- **xAI:** the buyer should define the decision, the current alternative and the success measure before any pilot. No platform is recorded as having access to both the repo and the Mac's run evidence without setup.

## 6. Three things kept apart (as they stood before the Founder's decisions in section 8)

| Recorded decisions (at `00e6a25`) | The Founder's desired outcome (memo) | The engines' recommendations |
|---|---|---|
| "Proven" is the one pre-registered test; the $10M figure was replaced (item 2) | $10M in revenue | All four accept revenue as the goal and treat the test as proof only |
| No trading; no restoration of the commercialization agents (item 6) | Commercial discovery; a Commercialization Agent deliverable | Three give that agent a job; Anthropic says the Founder should do it himself |
| Work order (item 8) | Less relaying, with approval authority kept | Anthropic reorders; the others keep the order |
| Shadow Self after the swap test (item 6) | Shadow Self and a harness as secondary outcomes | Four different timings |
| Kill date February 28, 2027 (item 11) | Unchanged | None asks to move it |

## 7. The decisions put to the Founder

Eleven, in the order they block each other: (1) whether the $10M revenue goal is written into the decision note; (2) the work order; (3) who does commercial discovery; (4) how many buyers, and when; (5) the near-miss rule; (6) an equal-cost text arm; (7) a forward test after a pass; (8) what to approve first for the workflow; (9) the coordinating platform, and whether the coordinator may also review; (10) which "Dot" was meant; (11) filing: the missing model name, and whether to save this synthesis.

## 8. Founder decisions made on this synthesis (December 6, 2026; added after sections 0 to 7 were written)

Each was put as one question. The Founder's words are quoted as typed. Tier 3.

| # | Question | Founder's words | Recorded as |
|---|---|---|---|
| 1 | Write the revenue goal into the decision note, leave the note alone, or decide later? | "A"; then, on the wording: "The 10M can come from anywhere and we have been point it towrds polymarket as that is programatic but we have agents researching other appraoches or at least we had agents running to come up with other ideas"; then "approved as written" | Decision note item 12 (commit `54548f5`; note sha256 begins `9e1f4133b1a3`). Before choosing, the Founder restated the goal: "I started this project to see if I could create useful divergent thinking as the latent space is rich and has question and answers that humans may not even know to answer and to prove this before we go look for any funding we would uses such thinking to get to 10 million in revenue. That is still the goal." |
| 2 | Keep the work order, move the Mac Mini check and swap test forward, or move only the Mac Mini check? | "1"; then, asked what that meant: "Finish the lists (the careful paperwork about which questions are related to each other)." | Order kept: lists first. Nothing written. |
| 3 | Who explores other approaches: the Founder, the old agents, a new helper built from scratch, or not yet? | "C"; then "why not build it right now - lets just do it and get it done"; then, after four reasons and "it's your call", "Approved as written" | Decision note item 13 (commit `1f2203a`; note sha256 begins `118616db66d1`): a new helper, from scratch, never reads its own output, requirements approved before any build. |
| 4 | Besides the helper, talk to possible customers now (3, 10, one paid pilot), not yet, or after the test? | "A" | Not yet; the helper gathers ideas first. Nothing written. |
| 5 | Near miss: keep "it is a FAIL", allow one pre-registered retry, or decide later? | "your pick please"; then "A" | Kept: a near miss is a FAIL. Nothing written. |
| 6 | Budget-rule principle: equal effort, equal steps, equal steps plus a boosted text arm, or no principle today? | "yes your pick"; then "A" | Equal effort (both arms the same total compute) is the aim for the budget rule. A note for the budget-rule session. The drafter's fallback (equal steps plus a boosted text arm if equal effort does not fit the hardware and $500) was **not** decided. |
| 7 | After a pass: promise a forward test now, decide after the result, or none? | "your pick"; then "A"; then "Approved as written" | Decision note item 14 (commit `616029c`; note sha256 begins `eeaa787711f3`). |
| 8 | First workflow piece: the morning summary, a Chief of Staff trial, Mission Control, or none yet? | "your pick"; then "A" | The morning summary first (already decided in item 7 on October 25, not built). When it is built relative to the lists was not decided. |
| 9 | Coordinating platform: Claude Code plus runner, Grok Bot, Codex plus runner, or not now? | "yoru pick"; then "D" | Not chosen. To be decided when the Chief of Staff work is next in line, after a real trial. |
| 9b | May the coordinator also count as an independent reviewer? | "yoru pick"; then "A" | No. That vendor's review must come from a fresh session that did not prepare the packet. |
| 10 | Which "Dot"? | "Openai dot" | OpenAI's Dot. |
| 11a | Accept the OpenAI answer with no model name, ask again, or report the model yourself? | "A" | Accepted as filed. |
| 11b | Save this synthesis, do not save it, or have a fresh session write one later? | "your pick"; then "A" | Saved as this file. |

**Anchoring, disclosed.** On decisions 5, 6, 7, 8, 9, 9b and 11b the Founder asked for the Systems Engine's pick before answering, and every answer matched the pick given (A at about 80%; A at about 65%; A at about 75%; A at about 70%; D at about 80%; A at about 85%; A at about 70%). On decision 8 the Systems Engine also told him it had suggested the same thing in its own unfiled answer. On decision 9 it told him that option A was its own maker's product. Decisions 1, 2, 3, 4, 10 and 11a were made without a recommendation. These are the Founder's decisions; the record shows which were made after hearing one.

**Sentences in the decision note that came from the drafter, not from the Founder's own words** (all were shown to him as the drafter's before he approved): item 12, "Item 6 is not changed by this item."; item 13, its last two sentences; item 14, "with both arms' forecasts locked before the questions resolve", the sentence beginning "How the forward test works", and its last sentence.

## 9. Not established, and owed

- Whether any commercialization or revenue agent is loaded on the host (`launchctl list | grep -ci -E "commerc|revenue"` was offered and not run). In his memo the Founder reported one as running; the records say both were unloaded April 19.
- What the dashboard shows.
- Whether equal-effort arms fit the Mac Mini and the $500 limit (the Mac Mini check has not been done).
- Whether the no-trading rule in item 6 is to be lifted. Item 12 says the $10M "can come from anywhere" and names Polymarket; item 6 says "No trading"; item 12 says item 6 is not changed. The question was not asked.
- Owed: a dated note in `docs/intent.md` pointing to items 12 to 14; a ledger entry for this session; requirements for the research helper (item 13) and for the morning summary; this session's handoff. The Step 0b lists job was stopped by the Founder at the start of this work and stays open for another session.

## 10. Process notes

One chat. The memo and the OpenAI, Google and xAI answers arrived as pastes with no instruction; the Anthropic answer arrived after the Founder's synthesis instruction, as a paste. All five files were copied, not retyped, and compared byte for byte before filing. Systems Engine errors, caught in-session: the first commit command stopped on two conditions it should have expected (a file already in place with identical content; one file not yet downloaded) and wrote nothing; two questions were asked in one message at decision 1 and the Founder answered one of them; a long pasted command was cut off in the terminal at item 14 and was replaced by a script file; "1" at decision 2 was ambiguous and was asked again rather than read. Web product facts in section 1 come from public pages found by search on December 6 and are not committed evidence.

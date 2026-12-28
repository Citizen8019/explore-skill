---
name: explore
description: Explores a design, build, purchase or "what is the best way" question, software or physical, without anchoring on the first answer. Use it unasked, before answering, when a choice is consequential or hard to reverse, such as choosing an architecture, a tool or a costly product; before planning a new phase of a project; or when the user says "explore", "second opinion", "exhausted all avenues" or "are you sure this is the best way". Not for routine, easily reversible choices, single-fact lookups, or research reports that only summarize a topic.
license: MIT
---

# Explore

Why this exists: asked for a simple solution, an agent tends to answer in one pass and miss a feature the existing
tool already offers. Helpers then inherit its bias: they read the project notes, the brief carries the agent's own
problem list, and the judge scores the agent's own wording.

## How far to go

- **Default: Steps 1 and 2.** Run them on a consequential question, asked or not, and when the user types `/explore`.
  Then give the answer, say what changed from your Step 1 answer, and end with "Stopped after Step 2."
- **Full round: Steps 3 to 5 as well.** Only for a foundational choice (one that most later work will rest on), before
  planning a new phase, or when the user explicitly asks for it: a full round, independent second opinions, several
  models, "exhausted all avenues", "are you sure this is the best way". Typing `/explore` alone does not ask for it.
- A full round costs several research-length agent runs. Never run it twice on the same question unless the user asks.
- An adversarial review always finds something: stop when two reviewers converge or a test shows no decision change.
- Answer routine, easily reversible questions directly, without these steps.

## Step 1. Goal, then your own answer

Write the outcome in the user's words and what success looks like in use (what they will see; the test that passes).
Keep the goal apart from the proposed mechanism and say if another mechanism could reach it. Ask only for a missing hard
limit that would change the answer (budget, size, rental rules, version); otherwise state the assumption.

Then, before any research or helpers, write your candidate list and one prediction to a scratch file outside the
project, or in your reply if you cannot write files. It is the baseline the result is compared with.

## Step 2. Inventory what exists; look for what would overturn your answer

- For each tool, device or material the decision touches, read its own release notes, manual, datasheet or source for
  capabilities not in use. Start with what is most likely to change the choice; follow a dependency further when it
  could overturn it. A search with no hits is not evidence that a feature is absent.
- If the user or the project already keeps a record of decisions or of what did not work (decision log, post-mortems,
  closed issues), search it for these tools and this kind of problem. Name the entries that rule an option out or
  change it.
- For the claim that decides the choice, cite the passage or observation and the version, model or setting it applies to.
- If the outcome can only be known by trying, recommend the cheap reversible trial now, and the purchase or build only
  if it passes.

## Step 3. Independent designers (full round)

Use up to three designers, from different model families where possible, each given the SAME facts-only brief:

- **In the brief:** who it is for, the goal and success in the user's words, hard limits and where each came from, and
  what exists (names, versions, sizes). Give starting URLs only for what already exists or for neutral reference
  documentation, never for one of your candidate solutions: such a link steers designers toward your shortlist. Include
  an observation when leaving it out could change what is feasible ("with the window behind the desk, the screen still
  glares at noon").
- **Not in the brief:** your diagnosis, preference, ideas and problem list.
- **Ask each for** the same five headings in 400 words or fewer, plus sources: recommendation and how success shows;
  alternatives weighed; what it reuses; failure modes and unknowns; cheapest first test and what each result means.
- **Each ends by reporting** what context it saw besides the brief, and any limit on its research.

A subagent may be shown things you did not send: project instruction files, git status, recent commit titles. Telling it
to open no files does not prevent that. Its research tools may also be narrower than yours, for example able to fetch a
URL but not to search the web; then the brief must carry the URLs it needs, of the two kinds allowed above. Put both in
the Step 5 report.

Routes, in this order:

1. **A fresh subagent**, if your app has them. Set its model explicitly, give it only the brief, and tell it to open no
   project files. Never use a fork, which inherits this conversation. In Claude Code, the built-in Explore and Plan
   agents start without `CLAUDE.md` files and git status; most other subagents get both.
2. **Another vendor's model, through the user.** Save the brief as one file, or show it in your reply. The user pastes it
   into a fresh chat with memory and personalization off, and pastes the answer back.
3. **Another vendor's command-line tool**, only if the user already uses one and it can start without the project's files.
4. **None of these:** say so and stop after Step 2.

**Before anything goes to another vendor, whether a brief in this step or the finalist plans in Step 4:** remove private
details the task does not need, show the user the exact text that will leave, and wait for their OK.

Never play several designers inside one chat. Do not build a runner script for this.

## Step 4. Compare

- Before reading the plans, fix the order of criteria: the success observation first, then hard limits, then preferences.
- Lay the plans side by side verbatim under shuffled labels (A, B, C), yours included, without author names.
- For each requirement mark Pass (evidence shows it), Fail (evidence contradicts it) or Unknown (evidence runs out). A
  confident promise and a candid estimate get the same mark on the same evidence. You know which plan is yours, so every
  Pass or Fail cites its evidence; without a citation it is Unknown.
- A hard-limit Fail rules the plan out. When a fact settles the choice, stop there.
- When a real judgment call is left, a blind judge from a model family that wrote neither finalist, reached by a Step 3
  route, picks one, or a hybrid only when every seam between its parts is checked. First cut the closing report on context
  and research limits from each plan and keep it for Step 5: it can tell the judge who wrote which plan. The judge gets
  the Step 3 brief, your ordered criteria and the rest of each finalist verbatim, so Step 3's check on what leaves
  applies; redact a private detail the same way in each plan and mark the spot. With no such family, say so and let the
  user choose.
- The user makes the subjective calls.

## Step 5. Report and write

Say what the round confirmed and overruled from Step 1, what each plan added, which model families actually answered (any
overlap), what leaked (brief bias, injected context), and what is still untried in real use, with the cheapest test for
it. Reveal the labels. Write the revised plan where the project keeps its plans, or in your reply if there is no project
or you cannot write files. Change no system, buy nothing, cut nothing.

# Step 2: Spec and decisions (feature and major)

The spec lives in its home repo (BC only: the BC repo; Mobi only, or BC and Mobi together: mobi). Linear issues, Linear documents and the other repo only **link** to it. Never copy a spec or a decision list anywhere else.

Every feature and major change is grilled, however small, and also when an approver asked for it ("implement it"). The assignee decides it (`gates.md`): the questions go to them, and their answers approve the spec.

**The bypass.** When an approver (`gates.md`) says plainly that no questions are needed ("go ahead, no questions", "it's clear enough", "just build it, don't ask"), skip the grill and the G2 stop, and write `grill skipped: "<their words>"` at the top of the spec's decisions. The facts, the three checks and the outside review (`steps/prove.md`) still run, and every concern they raise, a failed feature-sense check included, goes in the PR description's `## Concerns` instead of stopping the run. "Implement it" alone isn't a bypass.

## Feature

1. **Look up the facts.** Read the code, the issue and the repo's rules first. Record every fact they settle in the decision list as your call, with where it came from (`agent call, from <file or comment>`). Finding facts is your job: ask the assignee only for decisions.
2. **Run the three checks** in `checks.md` (code structure, UI fit, feature sense) before any code, and write them in the spec's `## Checks`.
3. **It doesn't make sense? Push back.** When the feature-sense check fails, stop before building with a `needs a decision` comment (`gates.md`): your reasons, and what you recommend instead. Never build it quietly.
4. **Grill the assignee** with mattpocock-skills `grilling` if it's installed; otherwise ask numbered questions yourself, each with your recommended answer. Ask what only a person can decide: what users expect, edge cases, a trade-off between two behaviors, what's out of scope. The decisions are theirs: wait for the answers.
   - **The assignee is in the session:** ask in the chat, a round at a time, until nothing is open.
   - **Anyone else, or an agent from Linear:** the questions go in the G2 comment (item 7), then the run stops.
5. **Write the spec** from `templates/feature-spec.md` to `docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md`. Every question goes into its `## Decisions` list, numbered (D1, D2…), with who decided: the assignee, the team lead, Alexis, or `agent call`. Questions still open are marked open, with your recommendation.
6. **A Mobi screen is added or changed? Make the mockup now** (step 4), before you stop, so the assignee approves the spec and the design in one stop.
7. **G2 Spec approval** (see `gates.md`), in one comment: the spec, the open questions, the mockup if there is one, and every later approval you can foresee. Set the status block to `Step: 2 Spec` and `Waiting on: G2 Spec approval (@<the issue's assignee, or the team lead when nobody is assigned>)`; with a mockup, `Waiting on: G2 Spec and G3 Design approval (@…)`.
8. **The answers approve it.** When the assignee answers the questions and asks for no other change, write their answers into the decisions and carry on: that passes G2, and G3 too when the mockup was in the same comment. Don't ask them to approve again. When an answer opens a new decision, ask it as the next round.
9. **After G2:**
   - Write a plan with superpowers `writing-plans` if it's installed, to `docs/superpowers/plans/YYYY-MM-DD-<topic>.md`.
   - Link the spec from the Linear issue.

## Major

1. **Create the folder** `docs/superpowers/specs/YYYY-MM-DD-<topic>/` from `templates/major/`:
   - `README.md`
   - `design.md`
   - `data-model.md` (if there's data)
   - `migration.md` (if there's a migration or conversion)
   - `delivery-plan.md`
   - `open-questions.md`
   - `decisions.md`
   - `decision-log.md`
   - `team-faq.md`
2. **Run the three checks** in `checks.md` and write them in `design.md`'s Checks section. A failed feature-sense check stops at `needs a decision`, as for a feature.
3. **Grill the assignee in rounds.** Settle what the code and the existing spec answer yourself first, and log it as an agent call. Use mattpocock-skills `grilling` if it's installed; otherwise ask the whole round of numbered questions yourself, each with your recommendation.
   - Append each round to `decision-log.md`: a `## Round N: <topic> (<date>)` heading, then a table with the columns `#`, `Question`, `Recommendation` and `Answer`.
   - IDs are stable (Q1, Q2…). Series letters are allowed for themed rounds (U, C, E…).
   - Each entry's status is Decided, Pending or Info. A decision made during implementation and reported afterwards is marked "controller call".
4. **Copy every binding outcome into `decisions.md`.** Where `decisions.md` and the rest of the spec disagree, `decisions.md` wins.
5. **G2 Spec approval after each round,** by the assignee. Their answers to a round approve it, as for a feature.
6. **After the last round:**
   - Write a plan per phase (superpowers `writing-plans`).
   - Link the folder from the Linear project and its issues. Never paste decisions into Linear documents.

## Work across BC and Mobi

The spec is in mobi. Once G2 approves it, the spec goes into mobi `main` through its **own small docs PR**, before any code, so the tag-bc side (or an agent that only has tag-bc) reads it from `main` and every link stays valid.

## Never

- **Customer names:** never write one in a spec. Use "Customer A", "Customer B".
- **Copies:** never keep a second copy of the spec or of the decisions.

Next: step 3 for major work that involves BC; otherwise step 4 if a Mobi screen changes and its mockup isn't approved yet; otherwise step 5.

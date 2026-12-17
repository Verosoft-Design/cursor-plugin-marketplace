# Step 6: Prove

## The bar by size

Every size ends with the outside review below.

- **Bug:** a test that fails before the fix and passes after.
  - Use superpowers `test-driven-development`, or business-central-al `business-central-al-tdd` in AL repos.
  - For anything non-obvious, use systematic debugging (superpowers `systematic-debugging`).
- **Bug with UI steps (mobi monorepo apps):** also reproduced in the running app before and after the fix, with screenshots. See "UI testing" below.
- **Feature:** tests for the new behavior, plus a walkthrough of the flow in the running app when a screen changes. See "UI testing" below. When several screens or flows change, run UI test rounds with tester subagents instead of walking it all yourself (see "UI test rounds" below).
- **Major:** all of the above, plus:
  - test campaigns per area, run as UI test rounds with a lane per area;
  - TestPage tests for every new or changed BC page;
  - a browser walkthrough with screenshots (`al-ui-test` for BC, and a visual check for Mobi);
  - a read-only real-data run where an agreement exists (G4);
  - an upgrade test for BC;
  - CI on the PR.

## The review: one outside pass, no loops

When the code is written and the tests pass, one fresh reviewer grades the branch, once.

1. **Start one reviewer subagent** that wrote none of the code. Give it the branch's full diff against `origin/main`, the spec with its `## Checks` (the Linear issue for a bug), this skill's `checks.md`, and the repo's rules (`AGENTS.md`, `docs/agents/*`). It reads and reports; it changes nothing.
2. **It grades the diff on this rubric,** a verdict per finding, blocking or non-blocking, each with its `file:line`:
   - **Structure:** the code sits where it belongs and reuses what exists, with no parallel abstraction or duplicate helper (`checks.md`).
   - **UI fit:** each new or changed screen matches its closest neighbours (`checks.md`); `n/a` with no screen.
   - **Feature sense:** the diff does what the spec's why needs, for the people it names, and duplicates nothing the product already does.
   - **Spec and repo rules:** every decision in the spec is built as decided, and the repo's rules hold.
3. **Fix the blocking findings, once,** then re-run the tests. That's the end of the review: the reviewer doesn't run again, and nothing else reviews the fixes.
4. **List every finding you don't fix** in the PR description's `## Concerns`, with its area, its verdict and why.

- **In AL repos, `bcq-review` runs once too,** before the reviewer. Its checks may run as subagents. Fix each finding, or say in the PR description why not. It doesn't run again after the fixes.
- **A screen built with impeccable gets its finish review once,** before the reviewer. Apply every fix it gives for UI fit; apply the others or list them in `## Concerns`. It doesn't run again.
- The PR's own reviews come after: the Verovia Review code and security reviews on the agent server, and the person who merges at G5.

## UI testing in the mobi monorepo apps (Mobi, Hub, Trax, Verovia)

Any bug with UI steps, and any feature that changes a screen, is proven in the **running app**, in addition to the committed tests above. How to sign in is in mobi's `docs/agents/development-access.md` and each app's `AGENTS.md`; follow them, don't copy them.

1. **Start the app's dev server** on localhost (Mobi 3000, Trax 3002, Verovia 3003, Hub 3004), then sign in with `bun run dev:login` from the app's folder. It saves `.auth/<app>/storage-state.json` for Playwright or agent-browser and `cookies.txt` for curl. Treat both as credentials and never commit them.
   - If dev login isn't set up on this machine (no `<APP>_DEV_AUTH_*` in the app's `.env.local`), use the **"needs UI test access"** hand-off in `gates.md`: a person runs the one-time `bun run dev:auth:setup`. Never skip the UI check.
2. **Use test data only:**
   - a test member, on the **Dev** environment and the **TA - TS** company;
   - never a customer environment or live business data;
   - create only the records the flow needs.

   Screenshots can't be scanned for customer names, so this rule is what keeps them clean. Tunnels (`bun run dev:tunnels`) are for people reviewing remotely, not for your own testing.
3. **Bug: reproduce, fix, reproduce.**
   - **Before changing any code,** follow the issue's steps in the app until you see the bug, and take a **before** screenshot.
   - **If you can't reproduce it,** stop and ask on the issue for the missing detail, with what you tried. Don't fix a bug you haven't seen.
   - **After the fix,** repeat the same steps and take an **after** screenshot.
4. **Feature: walk the flow.**
   - Go through the UX flow from the spec and the approved mockup as a user would, start to finish.
   - Include the edge cases the spec names: empty states, errors, permissions.
   - Take a screenshot of each key screen.
5. **Screenshots for the reviewer,** in two places, because mobi is private and GitHub's mobile app can't show images stored in the repo:
   - **On the Linear issue:** upload each one with the Linear MCP tools: `prepare_attachment_upload`, then PUT the file's raw bytes with the signed headers verbatim, then `create_attachment_from_upload`, one file at a time. Then show them as images, using each upload's `assetUrl`, in the **top-level** lifecycle comment that hands the work over (the G5 comment for a bug or feature): under **Before** and **After** for a bug, one per key screen for a feature. Never in Linear's agent-session thread, which the issue's comments don't show (`gates.md`, "Never in the agent-session thread"). Linear's apps show them to anyone signed in, phone included.
   - **In the repo:** commit them to `docs/pr-assets/<PR number>/` and show them in the PR description's Screenshots section (open the PR as a draft first to get the number). Add a link to the Linear issue there, for anyone reading on a phone.
   - Keep them few and small.
   - BC screenshots (`al-ui-test`, UI test rounds on BC pages) go to the same two places.
6. **Committed browser tests:** add a Playwright test (in the app's `e2e/`) only when the flow is already in that app's e2e suite, or for major work. Otherwise the committed test is a unit or integration test, and the walkthrough is the UI proof.

## UI test rounds with subagents

When a feature adds or changes several screens or flows, in a mobi app or on BC pages, and for major work, don't walk everything yourself. Run UI test rounds with tester subagents. This is how the PM refactor found most of its usability and logic problems before review.

- **Not for a bug or a one-screen change.** Walk those yourself, as above.
- **Lanes:** split the spec's flows into lanes by area, role or scenario. For example: the planner's flow, the technician's flow, permissions with empty and error states, and existing or imported data. Start one tester subagent per lane, all at once.
- **Each lane gets its own data:** its own test records, and on BC its own company or tenant, so lanes don't trip over each other.
  - In a mobi app, the testers share one running dev server. On the agent server, never start one per tester: memory is tight.
- **A short brief per tester:**
  - the spec's flows and decisions for its lane;
  - the user role, and how to sign in (test data only, as above);
  - what to check: the flow works as the spec says, the edge cases, wording and layout, empty and error states, permissions.

  Mobi testers drive the app with agent-browser or Playwright. BC testers use business-central-al `al-ui-test` on the BC server.
- **Testers only use the app.** They don't read or change the code, and they don't review anyone's work. Each finding is numbered and has:
  - one line saying what's wrong;
  - the steps to reproduce it;
  - a screenshot;
  - its weight: blocker, bug or polish.
- **You triage every finding:**
  - fix it;
  - defer it, with a line in the PR description;
  - or reject it, with the reason.

  You make the fixes, or give them to a build subagent and read its diff yourself (`steps/build.md`).
- **At most two rounds.** After your fixes, the same lanes re-test only what was fixed. Anything still open after round two goes in the PR description, not into a third round.
- **Screenshots:** keep the ones that show the final state for the PR, as above.

## How AL tests run, in this order

1. **CI:** push the failing test, show the red run, then push the fix.
2. **On the Verosoft agent server (orca-agents-1): `al-test`.**
   - `al-test --range <your test codeunits>` builds the branch with `TESTS`, publishes it to a free tenant of the agents' BC server (`bc-agents-0` on AKS, BC 26.5) and runs the codeunits. It prints PASS/FAIL per method with each failure's error and call stack.
   - `--range` takes a BC filter: `73332625`, `73332620..73332629` or `73332625|73332630`.
   - Exit codes: 0 all passed, 1 a test failed, 2 no tests matched, 3 runner or server error, 4 build or publish failed.
   - `al-compile [--tests]` only builds, in about 15 s. Use it to check the build before a hand-off or a PR.
   - **Red:** run your codeunit on the unfixed code and see it fail. **Green:** run it again after the fix. Put both results in the PR description and the G5 comment.
   - **Before calling a failure yours,** compare a full run (`al-test` without `--range`) with `main`'s baseline in the server's shared memory. `main` has failing tests of its own.
   - **Rebase on `origin/main` first.** A branch behind `main` can fail the `--tests` build on test code `main` has already fixed.
   - Never commit the `TESTS` symbol or the Library Assert dependency to `app.json`: `--tests` adds them to a temporary copy only.
3. **Otherwise, a reachable BC server,** with `al-run-tests`.
   - **No BC server yet, on Windows with Docker:** propose a local container first, set up with business-central-al `/bc-server-setup container`. Never set it up without the person's yes.
4. **Otherwise, the "needs a BC test run" hand-off** (see `gates.md`). Also use it when `al-test` exits 3: say what failed. Never skip the failing test.

As of 2026-10, tag-bc `main` has no AL test workflow. Its tests sit behind `#if TESTS`, which a normal build doesn't define. The `PM tests` workflow and the test-build setup arrive with tag-bc #193. Until then, only the agent server runs them by itself (`al-test`); elsewhere BC runs mostly end at the hand-off.

## Before a PR is marked ready

Run the customer-name check on the branch, the PR description and the release-notes entry:

```bash
python3 "<skill folder>/scripts/check_customer_names.py" --base origin/main <PR description file> docs/release-notes/unreleased/<ISSUE-ID>.md
```

- **Exit 1:** remove every name it lists (use "Customer A", "Customer B") and run it again.
- **Exit 2 with `no customer-name list` on stderr:** there's no names list on this machine. Write "Customer-name check not run: no names list on this machine." in the PR description and carry on. Any other error (a missing file, a missing `origin/main`) isn't this case: fix the command and run it again.

Finish with superpowers `verification-before-completion` if it's installed. Set the status block to `Step: 6 Prove`.

Next: step 7 for major work; otherwise step 8.

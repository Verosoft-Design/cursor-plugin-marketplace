---
name: lifecycle-release
description: Cut one version's release notes and stop for G6. For mobi, run mobi's `bun run release:mobi` step on a release branch and open the `chore(release): mobi <version>` PR; for tag, gather tag-bc's unreleased entries into notes ready to paste into Hub.
argument-hint: "[tag|mobi] [version]"
disable-model-invocation: true
---

# Release notes for a version

Arguments: `$ARGUMENTS`, the product (`tag` or `mobi`) and the version. If either is missing, ask for it.

Run this in the product's repo, from its root: tag-bc for `tag`, mobi for `mobi`. The entries live in `docs/release-notes/unreleased/`, one file per PR. Mobi and TAG work both live in Linear's TAG team, so a `mobi` entry with a `TAG-` ID is normal. `<skill folder>` is this skill's folder, the base directory shown when it loads.

Trax and Verovia release from mobi with `bun run release:trax-verovia <version>`, as mobi's `docs/release-notes/unreleased/README.md` says. Don't use this skill for them.

## mobi

Mobi has its own release step in mobi. Its `docs/release-notes/MOBI-RELEASES.md` covers the whole release: read it, and where it differs from this section, it wins. Cut the version on `main` before the code freeze, so the notes travel to staging and production with the code. Don't use `release_notes.py` for Mobi.

1. **Run the release step** on a branch from `main`:

   ```bash
   git fetch origin main
   git switch -c release/mobi-<version> origin/main
   bun run release:mobi <version> --date <production date, YYYY-MM-DD> > /tmp/release-notes-mobi-<version>.md
   ```

   - It refuses to change anything while an entry is wrong, and lists what to fix: links, pictures, length, names, a second highlight, a version that's too low. Fix the entries (or ask the PR author) and run it again.
   - Otherwise it writes the release into `apps/mobi/src/content/release-notes.json`, sets the version in `apps/mobi/package.json`, copies the highlight's pictures, writes the manual's page `wiki/mobi/release-notes.md` and syncs it, and moves the announced entries to `docs/release-notes/mobi/<version>/`.
   - A shared entry (`product: mobi, trax, verovia`) is announced once in each app: the step skips what Mobi already announced, and the last app to announce an entry moves it.
   - The notes are the Markdown that starts `## mobi <version>`; the lines after them come from the manual sync. Show the notes. If it says there's no highlight, say so: one entry needs a `title`, `image-mobi` and `image-mobi-dark`.
2. **Check them for customer names,** with the two files that hold the highlight's full text:

   ```bash
   python3 "<skill folder>/../feature-lifecycle/scripts/check_customer_names.py" /tmp/release-notes-mobi-<version>.md wiki/mobi/release-notes.md apps/mobi/src/content/release-notes.json
   ```

   - **Exit 1:** reword the entries it points to, run `bun run release:mobi --rebuild <version>`, and check again.
   - **Exit 2:** there's no names list on this machine. Say so.
3. **Open the release PR** `chore(release): mobi <version>` from `release/mobi-<version>` into `main`. Commit the files the step changed, by path: `apps/mobi/src/content/release-notes.json`, `apps/mobi/package.json`, `apps/mobi/public/static/release-notes/<version>/`, `wiki/mobi/release-notes.md`, `wiki/mobi/SUMMARY.md`, `apps/hub/src/content/mobi-documentation/content.json`, `apps/mobi/src/content/mobi-documentation/content.json`, `docs/release-notes/unreleased/` and `docs/release-notes/mobi/<version>/`. Put the notes in the PR body, with the highlight's light and dark picture.
4. **G6 Release: Stéphane approves** the release PR (Alexis can approve any release). Ask in the chat if the approver is here. Otherwise, post the PR link and the notes as a comment for `@stephane.levert` and stop. **Never merge the release PR before that approval.**
   - **Changes during review:** edit the entries in `docs/release-notes/mobi/<version>/`, or in `unreleased/` for a shared entry that hasn't moved yet, and add any missing entry to `docs/release-notes/mobi/<version>/`. Then run `bun run release:mobi --rebuild <version>`, check names again and push. It keeps the date and the version, and refuses to drop an entry.
5. **After approval,** the release PR merges into `main` before the code freeze. There's nothing to move and nothing to paste into Hub: Mobi's new-version window reads the JSON, and the manual page is generated. Mobi then ships as usual: the code freeze merges `main` into `staging`, and the `mobi-<version>-production` PR from `staging` into `mobi` deploys production.
6. **Tag the production merge** once `mobi-<version>-production` has merged into `mobi`:

   ```bash
   git fetch origin mobi
   git tag mobi-v<version> <production merge commit>
   git push origin mobi-v<version>
   ```

7. **Publish to the help site** once mobi's help site (`apps/help`, mobi #2650) has merged and `bun run help:publish tag` publishes Mobi's releases (`publishTagReleases` in `apps/help/scripts/publish.ts`): run it after the production merge and open its PR. Until then, say there's nothing to publish.

## tag

1. **Draft the notes,** without moving anything:

   ```bash
   python3 "<skill folder>/release_notes.py" gather --dir docs/release-notes --product tag --version <version> > /tmp/release-notes-tag-<version>.md
   ```

   If it reports invalid entries, list them, fix them (or ask the PR author), and run it again. Show the drafted notes.
2. **Check them for customer names:**

   ```bash
   python3 "<skill folder>/../feature-lifecycle/scripts/check_customer_names.py" /tmp/release-notes-tag-<version>.md
   ```

   - **Exit 1:** reword every line it lists, then check again.
   - **Exit 2:** there's no names list on this machine. Say so.
3. **G6 Release: Stéphane approves** the notes and the release (Alexis can approve any release). Ask in the chat if the approver is here. Otherwise, post the drafted notes as a comment for `@stephane.levert` and stop. Never apply the notes before that approval.
4. **After approval,** move the entries and commit them in a PR (repo rules from `AGENTS.md`):

   ```bash
   python3 "<skill folder>/release_notes.py" gather --dir docs/release-notes --product tag --version <version> --apply
   ```

   The files move to `docs/release-notes/<version>/`.
5. **Say where to paste the notes.** Until Hub has a write API, a person pastes them in the "TAG release notes" document in Hub's Documentation Management, with one entry per version.

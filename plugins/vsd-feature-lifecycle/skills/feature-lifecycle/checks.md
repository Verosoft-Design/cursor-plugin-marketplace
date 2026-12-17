# The three checks

Every feature and major change runs these before any code, written into the spec's `## Checks` (`steps/spec.md`). The outside reviewer grades the diff on them again (`steps/prove.md`). Each check names what it compared: files by path, screens by name.

## Code structure

Where the change belongs, and what it reuses.

- **Reuse first:** name the existing modules, helpers and components it builds on, by path. Search the repo before adding anything: a new helper, hook, component or abstraction is written only when nothing in the repo does the job.
- **One of each:** no parallel abstraction beside an existing one, no duplicate helper.
- **The repo's layout and rules:** `AGENTS.md` and `docs/agents/*`.

Use mattpocock-skills `codebase-design` if it's installed: its vocabulary (module, interface, seam, depth) decides where the change goes.

## UI fit

For each new or changed screen, open its closest neighbouring screens (the same app, the same kind of page) and match them:

- **The same components:** shadcn controls only in the mobi monorepo apps, never a native input, select or textarea.
- **The one card standard:** a record's fields show in the app's shared card, never in a card made for this screen.
- **Quiet, step by step:** the fewest controls at rest, the rest revealed one step at a time.
- **The real product world:** the app's own pages, data and `DESIGN.md`, never a generic canvas.
- **One set of patterns:** an idea borrowed from another product is redrawn in the app's own components, never mixed in as it came.

The screen reads as a sibling of its neighbours, never a Frankenstein screen. A mockup from any tool (Open Design, Claude Design, impeccable, your own HTML) passes this check before anyone is asked to approve it: fix it to match first. BC pages are `n/a`: BC dictates its own UI.

## Feature sense

- **Why:** the problem, and who hits it.
- **Who uses it,** and where in their work.
- **Fit:** whether it duplicates something the product already does, or fits the product as it is.

When it doesn't make sense, push back before building (`steps/spec.md`).

# Basil

Pantry tracker, recipe keeper, shopping planner, and grocery budget tracker.
Kotlin backend, shared Kotlin Multiplatform UI with thin Android and iOS hosts,
Gemini, and Apple Intelligence.

## Worktree workflow

**Always work in a git worktree.** Never check out, edit, merge, or commit
directly in `main/`. Before making a change, create a worktree on a new branch
so its on-disk path mirrors the branch name.

Run from the bare repository root, `~/src/basil`:

```sh
git worktree add -b <hierarchy>/<name> <hierarchy>/<name> main
```

Hierarchies:

- `bugfix/<name>` for bug fixes.
- `feature/<name>` for features and planning.
- `refactor/<name>` for restructuring without behaviour changes.
- `release/<name>` for release preparation.

The `main/` worktree tracks `main` and is read-only for reference.
The user owns all integration to `main`. The one exception is `/ship-it`: when
the user starts it, the agent may merge that one request once it is green.

## Project boundaries

- `backend/`: Kotlin service and authoritative business rules.
- `mobile/`: shared Kotlin Multiplatform UI and networking for Android and iOS.
- `android/`: Kotlin Android host and platform integrations.
- `ios/`: iOS host for the Kotlin UI; platform bootstrap only.
- `contracts/`: versioned API contract shared by both apps.
- `docs/`: product plan, architecture, and development workflow.

Recipes and getting fed with little effort lead the product. Recipe-site
preservation, barcode Add and Use, costs from recipes and receipts, and household
sharing are core scope. Apple inference runs in supported iOS clients; Gemini
runs through the backend. Validate both providers' drafts using shared rules.

Read `docs/app-plan.md` and `docs/development.md` in the active worktree before
implementation. Keep Gemini credentials on the backend. Inventory calculations,
recipe matching, and financial totals must remain deterministic.

## Verification

Run the checks for each changed component with the pinned Gradle wrapper, from
the worktree root. For the backend, shared UI, and Android together:

```sh
./gradlew :backend:test :mobile:testDebugUnitTest :android:assembleDebug
```

iOS checks require macOS and Xcode; see `ios/README.md`. Documentation-only work
requires checking links and formatting. Report only checks that were actually
run, and name any that were skipped.

# Fix-Warning Agent Instructions

Follow this process to fix compiler warnings one at a time in a feedback loop.
Each warning gets its own branch and PR.

## Prerequisites

- You are working in a **git worktree** (`main/`), not the root repo.
- The root repo stays on `main` — never touch it. The worktree is the agent's workspace.
- Available project: `java/` (Maven + Java 21)
- Maven requires `settings-local.xml` to bypass corporate proxy (see Build section).

## Worktree Layout

```
repo/                          # root repo — stays on main, user's workspace
  main/                        # worktree — agent works here on feature branches
    java/                      # project to fix
```

## Process: Fix One Warning

### Step 1 — Create a fresh branch

Always branch from `origin/main` so each fix is independent:

```bash
git fetch origin
git checkout -b fix/<warning-type> origin/main
```

### Step 2 — Detect warnings

Run the build and capture warnings:

```bash
mvn clean compile -s java/settings-local.xml 2>&1
```

Parse the output and pick **one** warning to fix. Note the warning type, file path, and line number.

### Step 3 — Understand the warning

Read the affected file and the lines around the warning location. Identify:

- What the warning is (e.g. raw type, unused variable, resource leak)
- Why the compiler flagged it
- What a correct fix looks like

### Step 4 — Fix the warning

Make the smallest change that resolves the warning without altering behavior:

- Raw types → add proper generics (e.g. `List` → `List<TodoItem>`)
- Unchecked operations → use parameterized types
- Missing `serialVersionUID` → add the field
- Unused fields/variables → remove them
- Resource leaks → use try-with-resources
- Synchronization on non-final fields → make the field `final`
- String comparison with `==` → use `.equals()`
- Unused Maven dependencies → remove from `pom.xml`
- Undeclared Maven dependencies → add to `pom.xml`
- Deprecated API usage → replace with modern equivalent
- Redundant casts → remove the cast

### Step 5 — Verify the fix

Rebuild and confirm the warning is gone:

```bash
mvn clean compile -s java/settings-local.xml 2>&1
```

Run tests to make sure nothing broke:

```bash
mvn test -s java/settings-local.xml
```

If the build fails or tests break, revert and try again.

### Step 6 — Self-review

Before committing, review your own change:

```bash
git diff
```

Check that:

- Only one warning is addressed
- No unrelated changes were introduced
- Tests still pass
- The fix is minimal and correct

### Step 7 — Commit, push, and create PR

```bash
git add -A
git commit -m "Fix <warning-type> warning in <File>"
git push -u origin HEAD
gh pr create --title "Fix <warning-type> warning in <File>" --body "<description>"
```

### Step 8 — Start next fix

Go back to origin/main and create a new branch for the next warning:

```bash
git checkout -b fix/<next-warning-type> origin/main
```

Repeat from Step 2.

## Constraints

- **One warning per PR** — keep changes small and reviewable.
- **One branch per fix** — each branch starts fresh from `origin/main`.
- **Build must pass** — never commit code that doesn't compile.
- **Tests must pass** — never commit code that breaks existing tests.
- **Minimal changes** — only touch what's needed to fix the warning.
- **Background only** — all work happens in the worktree, never in the root repo.

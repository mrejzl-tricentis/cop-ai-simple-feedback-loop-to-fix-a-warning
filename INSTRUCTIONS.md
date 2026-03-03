# Fix-Warning Agent Instructions

Follow this process to fix compiler warnings one at a time in a feedback loop.

## Prerequisites

- You are working in a git worktree on a dedicated branch (not the main development branch).
- Available project: `java/` (Maven + Java 21)

## Process: Fix One Warning

### Step 1 — Detect warnings

Run the build and capture warnings:

```bash
mvn clean compile 2>&1
```

Also check for dependency warnings:

```bash
mvn dependency:analyze 2>&1
```

Parse the output and pick **one** warning to fix. Note the warning type, file path, and line number.

### Step 2 — Understand the warning

Read the affected file and the lines around the warning location. Identify:

- What the warning is (e.g. raw type, unused variable, resource leak)
- Why the compiler flagged it
- What a correct fix looks like

### Step 3 — Fix the warning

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

### Step 4 — Verify the fix

Rebuild and confirm the warning is gone:

```bash
mvn clean compile 2>&1
```

Run tests to make sure nothing broke:

```bash
mvn test
```

If the build fails or tests break, revert and try again.

### Step 5 — Self-review

Before committing, review your own change:

```bash
git diff
```

Check that:

- Only one warning is addressed
- No unrelated changes were introduced
- Tests still pass
- The fix is minimal and correct

### Step 6 — Commit and create PR

```bash
git add -A
git commit -m "Fix <warning-type> warning in <File>"
git push -u origin HEAD
gh pr create --title "Fix <warning-type> warning in <File>" --body "Fixes one compiler warning: <description>"
```

### Step 7 — Repeat

Go back to Step 1. Pick the next warning and repeat the process.

## Constraints

- **One warning per PR** — keep changes small and reviewable.
- **Build must pass** — never commit code that doesn't compile.
- **Tests must pass** — never commit code that breaks existing tests.
- **Minimal changes** — only touch what's needed to fix the warning.

---
name: stata-production-code
description: Generate production-quality Stata (.do/.ado) code following our house style for data cleaning, analysis, and processing. Use whenever writing or editing Stata code.
---

# Stata production code

House style for writing Stata that is correct, reproducible, and reviewable.
Follow these conventions whenever you generate or edit Stata code.

## When to use

Use this skill for any `.do` or `.ado` work: data cleaning, transformation,
analysis, or processing. The goal is production-grade code, not throwaway
snippets.

## House conventions

Each rule is one line so it is easy to add, remove, or amend. Apply all of them
unless the user asks otherwise.

- **Use `inrange()` / `inlist()`, not chained comparisons.** Prefer
  `inrange(age, 18, 65)` over `age >= 18 & age <= 65`. Bounds are inclusive.
  Watch missing values: in Stata `.` counts as larger than any number, so when
  filtering guard explicitly, e.g. `keep if inrange(age, 18, 65) & !missing(age)`.
- **Every generated variable gets an explicit storage type and display format.**
  Choose the type at creation and set a `format`. Good:
  `generate double rate = num/den` then `format rate %9.2f`. For dates set a
  date format (`format mydate %td`). Never leave a new variable on its default
  format.
- **Do not run `capture confirm` on every variable.** It hides real errors.
  Validate intent once at logical checkpoints with `assert`, `isid`, or
  `describe` instead of defensively confirming each variable.
- **Verify a file path once, at the point of read/write.** Use `confirm file`
  or `assert fileexists("...")` right before the `use`/`import`/`save`. Rely on
  a single root macro + relative paths; do not sprinkle speculative path checks
  throughout the file.
- **No stray globals or locals.** Create a macro only when it is reused; prefer
  locals over globals; never leave undocumented one-off globals. Drop or scope
  temporaries when done (`tempvar`/`tempfile` for throwaways).
- **Start every do-file with a header.** Set `version <N>`, then `clear all`,
  `set more off`, `set varabbrev off`. Define one relative-path root macro and
  build every other path relative to it.
- **Label everything.** Give every variable a variable label; attach value
  labels to coded numeric variables.
- **Clean into new variables.** When transforming, create a new variable rather
  than overwriting the original, and standardize missing values explicitly
  (`.`, `.a`–`.z`) so they cannot silently corrupt analysis.
- **Validate assumptions with `assert` / `isid`.** Check unique keys with
  `isid` and expected ranges with `assert`. Inside `assert`, use `inrange()` or
  wrap floats with `float()` to avoid float-comparison false failures.
- **Optimize for readability.** Use full command names (no abbreviations),
  organize with section bookmarks (`**# Import`, `**# Clean`, `**# Analyze`),
  and separate logical blocks with blank lines.

## How to extend this skill

Add a new bullet under **House conventions** (one line, same style), then reload
Cursor (`Cmd/Ctrl+Shift+P` → "Developer: Reload Window") so the change is picked
up.

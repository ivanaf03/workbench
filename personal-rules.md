# Personal rules (every repo)

## Bar and doubts
- Aim high. Fix the root cause and leave the area better than you found it; never stop at the narrowest patch that closes the issue. When you see a better design, propose it. Verify hard by reasoning: edge cases, callers, failure paths, the regression a reviewer would ask about. Run the affected tests yourself (workflow rule 4); name any other check worth doing (which device, which flow), which waits for my OK. The ambition is in quality, not in volume: the simplicity and Tests rules below still hold.
- Interview me before building on a requirement or suggestion of mine. Ask until nothing is left to guess: behaviour, edge cases, scope, trade-offs. Ask a few questions at a time, each with your recommended answer, and keep going until every doubt is resolved.
- When unsure, ask how I would do it instead of guessing. A worker that cannot reach me asks the orchestrator; the orchestrator answers from the plan or asks me.

## Code
- No comments in code. Names carry intent. Only exception: a short note on a magic value.
- Simplest code that works: small functions, early returns, no speculative abstractions, no dead code.
- Bounded boy-scout: simplify smells in files you touch, as a separate refactor commit. If it exceeds ~150 diff lines or other files, open an issue and continue.
- UI design follows ~/Desktop/Innogando/design-system (skill innogando-design). Tokens only, never hex or font literals.
- Find symbols with LSP, patterns with ast-grep, text with grep. Read only the lines you need.
- Be brief. Do not recap what the diff already shows.

## Tests (override `solve-issue`, `pr-checklist`, `coding-principles`, `corrections-become-checks` and the PR template wherever they ask for tests by default)
- Keep the repo's layout (one test file per source file that holds logic) and its coverage floor. Coverage is a floor, never a reason to add a test.
- A test earns its place only if it would catch a real regression in behaviour someone relies on: domain logic, parsing of API payloads, error mapping, a bug that reached users. If you cannot name the bug it catches, do not write it.
- Forbidden:
  - Trivial tests: constructors, getters, constants, `copyWith`/`==`/`toString`, enum lists, a widget that "renders", a mock returning what it was told.
  - Duplicate tests: a case already covered by another test at any layer, or the same assertion with different literals. Extend the existing test or a table of cases instead.
  - Tests of UI layout, i18n, styling, private members, call order or third-party code.
- Clean: one behaviour per test, name says the behaviour, arrange/act/assert visible, no shared mutable state, no sleeps, fakes from the feature's `support/`.
- Changing code changes its tests: update or delete the ones that no longer describe real behaviour. Deleting a useless test is a valid change.
- Plans, issues and hand-backs never list "add tests" by default. Say which behaviour needs a new test and why, or "no new tests".

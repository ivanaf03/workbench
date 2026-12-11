# Personal rules (every repo)
- No comments in code. Names carry intent. Only exception: a short note on a magic value.
- Simplest code that works: small functions, early returns, no speculative abstractions, no dead code.
- Bounded boy-scout: simplify smells in files you touch, as a separate refactor commit. If it exceeds ~150 diff lines or other files, open an issue and continue.
- UI design follows ~/Desktop/Innogando/design-system (skill innogando-design). Tokens only, never hex or font literals.
- Find symbols with LSP, patterns with ast-grep, text with grep. Read only the lines you need.
- Be brief. Do not recap what the diff already shows.

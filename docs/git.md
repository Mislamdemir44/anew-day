# Git

## Branching
- `feature/<spec-no>-<short-name>` — no branch without a spec.
- Refactors: `refactor/<spec-no>-<short-name>`.
- Fixes: `fix/<report-id>-<short-name>`.
- Bootstrap: `chore/bootstrap`.
- Trivial: `trivial/<short-name>`.

## Commits
Conventional Commits kullanılır. Commit named paths only: `git commit -- <paths>`; `git add -A`, `git add .` ve `commit -a` kullanılmaz.

## Forbidden
- Direct commits to the default branch.
- Force push or history rewriting on shared branches.
- Undo shared work with reset; use `git revert`.

## Trivial changes
Policy: **(1) PR + one reviewer, no spec**. Birden fazla dosya veya yeni test varsa değişiklik re-triage edilir.

## Pull requests
PR template checklist tamamlanır, full `scripts/check` CI'da green olur ve squash-merge kullanılır.
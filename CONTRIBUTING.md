# Contributing

Thanks for contributing! Full standards live in [ENGINEERING.md](https://github.com/nexisoft/.github/blob/main/ENGINEERING.md). The short version:

1. **Pick or open an issue** describing the change.
2. **Branch from `main`:** `feature/<issue>-<short-desc>` or `fix/<issue>-<short-desc>`.
3. **Commit** using [Conventional Commits](https://www.conventionalcommits.org): `feat: ...`, `fix: ...`, `chore: ...`.
4. **Open a pull request** to `main` and fill in the template. Keep PRs small and focused.
5. **CI must pass** and at least one reviewer must approve.
6. **Squash merge**, then delete your branch.

## Code review expectations
- Reviewers respond within one working day.
- Review for correctness, security, readability and tests — not personal style (that's what linters are for).
- Authors resolve every comment (fix, or reply explaining why not).

## Never commit
`.env` files, API keys, passwords, private keys, database dumps or client data.

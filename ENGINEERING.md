# Engineering Standards

## 1. Repository naming

`<type>-<client-or-domain>-<component>` — lowercase, hyphen-separated.

| Prefix | Use | Example |
|---|---|---|
| `saas-` | Our own SaaS products, sold to many customers | `saas-hr-api`, `saas-hr-web`, `saas-hr-mobile` |
| `int-` | Internal software used only by Nexify | `int-website`, `int-ops-dashboard` |
| `client-` | Client projects | `client-acme-web`, `client-acme-mobile` |
| `lib-` | Shared libraries / packages | `lib-ui-kit`, `lib-auth` |
| `infra-` | Infrastructure, IaC, deployment | `infra-terraform`, `infra-k8s` |
| `tool-` | Scripts, CLIs, dev tooling | `tool-db-backup` |
| `poc-` | Experiments (archive or delete after 90 days) | `poc-ai-chatbot` |
| `lab-` | Learning, training & intern practice | `lab-vue`, `lab-nuxt` |

**`saas-` vs `client-`:** if one product is sold to many customers, it's `saas-`. Customer-specific needs go in as configuration, feature flags or plugins inside the SaaS repo — never a fork per customer. Use `client-` only for software built for one customer.

**`lab-` repos:** private. Interns still use branches and PRs here — it's practice for the real flow. Archive (don't delete) when the training ends.

Every repo is **private by default** and tagged with custom properties: `type` (saas / internal / client / lib / infra / lab) and `client` (where relevant).

## 2. Git flow

We use **GitHub Flow**:

```
main  ──●────●────●────●──   (always deployable, protected)
         \       /
feature/123-login●
```

- `main` is protected: PR required, ≥1 approval, CI must pass, no force-push.
- Branch from `main`, keep branches short-lived (< 1 week).
- **Squash merge** into `main`; delete the branch after merge.
- Client projects that need a staging gate may add a protected `staging` branch → staging env; `main` → production.

### Branch names
`feature/<issue>-<short-desc>` · `fix/<issue>-<short-desc>` · `hotfix/<short-desc>` · `chore/<short-desc>` · `docs/<short-desc>`

### Commit messages — [Conventional Commits](https://www.conventionalcommits.org)
```
feat(auth): add password reset
fix(api): handle empty cart on checkout
chore(deps): bump laravel to 11.x
```

## 3. Releases

- Semantic versioning: `vMAJOR.MINOR.PATCH`.
- Tag releases on `main`; production deploys from tags / GitHub Releases.
- Each release has notes (GitHub auto-generated notes are fine).

## 4. Secrets & security

- Never commit `.env`, keys or credentials. Use **GitHub Actions secrets** and **environments** (`staging`, `production`) with required reviewers for production.
- Enable Dependabot alerts, secret scanning and push protection on every repo.
- If a secret is ever committed: rotate it immediately — removing it from history is not enough.

## 5. Every repo must have
- `README.md` — what it is, how to run it locally, how to deploy
- `.env.example` (no real values)
- `CODEOWNERS`
- CI that runs lint + tests on every PR

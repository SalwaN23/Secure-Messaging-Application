# Contributing — P2 Secure Messaging

## Team roles

| Member | Name | Role | Primary ownership |
|---|---|---|---|
| A | Salwa Naciri | Crypto / Client | Key generation, keystore, hybrid encryption, signatures, client CLI, fingerprints/TOFU |
| B | Chaimaa Fadil | Server / Integration | Relay server, auth/sessions, persistence, replay verification, TLS/lab, integration and attack tests |

Both members must be able to explain and defend every committed line during the oral defense.

## Daily workflow

- Commit every day. Target **1–3 small, focused commits per person per day**.
- Each commit must be a real increment: one file group, one function, or one test. No padding.
- Commit from your own machine with your own Git identity:
  - `git config user.name "Your Name"`
  - `git config user.email "your-github-email@users.noreply.github.com"`
- Before starting work:
  - `git switch main`
  - `git pull --rebase`
- Use Conventional Commits: `feat:`, `fix:`, `chore:`, `docs:`, `test:`, `ci:`.
- Stage files explicitly. Never use `git add .`.
- Never commit secrets, private keys, `.env`, `*.db`, `*.pem`, `*.key`, captures, or real personal data.
- If you are blocked, commit a test or documentation increment instead of leaving the day empty.

## Branch and PR rules

- One issue → one branch → one PR.
- Branch names: `m<phase>/<owner><issue>-<slug>`, for example `m0/b3-protocol-docs`.
- PR body must include `Closes #<issue-number>`.
- The other member reviews the PR.
- Required before merge: CI green and 1 approval.
- **No squash merges.** Use a merge commit or rebase-and-merge so individual commits remain visible.
- Delete the branch after merge.
- Day 1 bootstrap exception: Chaimaa’s tasks 1 and 2 may be committed directly to `main` while branch protection is being set up. Task 3 must use branch `m0/b3-protocol-docs` and a PR reviewed by Salwa. From Day 2 onward, every issue uses a branch and PR.

## Choosing the next task

1. Open GitHub Issues.
2. Filter by your owner label and the current milestone, for example:
   - `is:open label:owner:B label:"M0"`
3. Sort by `priority:P0`, then `priority:P1`.
4. Work one issue at a time and close it with a PR.
5. If an issue grows beyond 1–2 days, split it into smaller issues.

## AI use

AI assistants are allowed for understanding, planning, debugging, and scaffolding. All use must be declared in `docs/ai-usage.md` with:

- tool name;
- purpose;
- files or areas affected;
- how the output was verified.

You must be able to explain every line you commit. Never commit AI-generated secrets or keys.

## Security and lab rules

- All attacks run only in the isolated lab: `docker-compose.yml` with an `internal: true` network and no Internet access.
- Never scan, test, or attack systems you do not own or lack written authorization to test.
- Use synthetic users and data only.
- TLS protects transport; E2EE protects message contents. Both are required.
- Replay and ordering protection is enforced on the recipient client.
- Fingerprints must cover both the RSA encryption key and the Ed25519 signing key.

## Day 1 — Chaimaa (Member B)

Day 1 is bootstrap day. Tasks 1 and 2 may go directly to `main` if branch protection is not yet active. Task 3 must go through a PR.

### Task 1 — CI and pre-commit

**Files:**
- `.pre-commit-config.yaml`
- `.github/workflows/ci.yml`

**What each contains:**
- `.pre-commit-config.yaml`: ruff, ruff-format, gitleaks, trailing-whitespace, end-of-file-fixer, check-yaml, and check-added-large-files.
- `.github/workflows/ci.yml`: Python 3.11, install `.[dev]`, run `ruff check .`, run `pytest -q`, and run gitleaks. If no tests exist yet, temporarily allow pytest exit code 5 and remove that allowance once tests exist.

**Commit message:**
`ci: add pre-commit hooks and GitHub Actions CI`

**Branch:** direct to `main` for Day 1 bootstrap, or `m0/b1-ci` if branch protection is already active.

**Done when:** `pre-commit run --all-files` passes locally and CI is green.

### Task 2 — GitHub templates and issue tracker

**Files:**
- `.github/ISSUE_TEMPLATE/feature.md`
- `.github/ISSUE_TEMPLATE/bug.md`
- `.github/ISSUE_TEMPLATE/security-task.md`
- `.github/PULL_REQUEST_TEMPLATE.md`
- `docs/issue-tracker.md`

**What each contains:**
- Issue templates: owner, milestone, scope, acceptance criteria, test plan, and security notes.
- PR template: linked issue, summary, test plan, security checklist, AI usage note, and review checklist.
- `docs/issue-tracker.md`: the corrected issue list with milestones, owners, labels, days, and done-when criteria.

**Commit message:**
`chore(github): add issue/PR templates and issue tracker`

**Branch:** direct to `main` for Day 1 bootstrap, or `m0/b2-templates` if branch protection is already active.

**Done when:** templates appear in the GitHub UI and the tracker contains all issues with `owner:`, `area:`, `type:`, and `priority:` labels.

### Task 3 — Protocol spec and AI-usage docs via PR

**Files:**
- `docs/protocol-spec.md`
- `docs/ai-usage.md`

**What each contains:**
- `docs/protocol-spec.md`: participants, goals and non-goals, envelope fields, canonicalization, registration/login, key publication and lookup, fingerprint verification covering RSA and Ed25519, send/receive, offline delivery, replay/ordering, error codes, and sequence diagram placeholders.
- `docs/ai-usage.md`: declaration that the plan and scaffold were AI-assisted, with tool name, purpose, affected files, and verification notes.

**Branch:** `m0/b3-protocol-docs`

**Commit message:**
`docs(protocol): add protocol-spec and AI-usage skeletons`

**PR:** `Closes #<M0-B2 issue number>`. Salwa reviews.

**Done when:** Salwa approves and the PR is merged without squash.

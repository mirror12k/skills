---
name: open-sourcing-repository-preparation
description: This skill should be used when the user asks to "open source this repo", "prepare this repository for public release", "make this project public", "scrub this repo before publishing", "pick a license", or "set up a public GitHub repo". Covers naming, history squashing, removal of internal references, secrets scanning, gitignore hygiene, README/LICENSE/docs, build workflows, and post-publish repository settings.
---

# Open Sourcing a Repo on GitHub

Prepare an internal codebase for public release so that an outsider can understand, build, and use it, and so that nothing private ships with it. Work through the steps in order. Publishing is effectively irreversible: anything pushed to a public repo (including old commits, forks, and cached copies) should be assumed permanently exposed. Do not push or change repository visibility until the user has reviewed the Final Review results.

## Workflow

### Step 1: Start from a clean workspace with squashed history

Do not carry over history from internal sources. Old commits routinely contain deleted secrets, internal URLs, and personal details, and rewriting them in place is error-prone.

1. Copy the working tree (without `.git`) into a new, empty directory.
2. Run `git init` and make a single initial commit.
3. Use a neutral author identity for that commit that is appropriate for the public (a personal public email or a GitHub noreply address).

Perform the remaining steps in this clean copy, so the internal original stays untouched.

### Step 2: Scrub internal references

Search the entire tree (code, configs, docs, tests, fixtures, CI files, comments, TODOs) for:

- Internal email addresses, usernames, employee names, and team names
- Internal domains, hostnames, IP ranges, Slack/Jira/Confluence/wiki links, and internal package registries
- Internal project codenames and customer names
- Absolute file paths that include usernames (e.g. `/Users/...`, `/home/...`)

Useful starting points:

```sh
grep -rInE '(@internal-domain\.com|\.corp\b|\.internal\b|jira|confluence|slack\.com/archives)' .
grep -rInE '(/Users/|/home/)[A-Za-z0-9._-]+' .
```

Substitute the user's actual domains and names. Replace each hit with an external-facing equivalent or remove it. Documentation (README, `docs/`, comments, changelogs) should reference only public identities and public URLs.

Also check the commit message of the single new commit: remove trailers such as `Co-authored-by:` and any other extraneous metadata that identifies internal people or tools.

**Dependencies:** inspect `package.json`, `requirements.txt`, `pyproject.toml`, `go.mod`, `Cargo.toml`, `Gemfile`, lockfiles, Dockerfiles, and submodules for packages, registries, or git URLs that are internal or not yet open source. List each one for the user as a **release risk**: the project cannot be built by outsiders until those dependencies are published or replaced. Also check lockfiles for private registry URLs and embedded tokens.

### Step 3: Audit for secrets

This step cannot be undone after publication; be thorough.

- Scan the working tree and (before squashing, in the original) the full history with a leak detector if available: `gitleaks detect`, `trufflehog filesystem .`, or `detect-secrets scan`.
- Always also run manual greps, since scanners miss custom formats:

```sh
grep -rInEi '(api[_-]?key|secret|token|passwd|password|private[_-]?key|BEGIN (RSA|EC|OPENSSH|PGP) PRIVATE)' .
```

- Look for committed `.env*` files, `*.pem`, `*.key`, keystores, cloud credentials files, kubeconfigs, database dumps, and `terraform.tfstate`.
- Check test fixtures, sample data, and notebooks for real customer data, PII, or live credentials.

Treat any credential that ever existed in the internal repo history as compromised if it is still valid; tell the user to rotate it, since squashing only protects future exposure.

### Step 4: Repository hygiene and gitignore

- Add or update `.gitignore` to exclude build outputs and intermediates (`build/`, `dist/`, `target/`, `node_modules/`, `__pycache__/`, `*.egg-info/`), OS and editor files (`.DS_Store`, `.idea/`, `.vscode/` unless intentionally shared), and env files (`.env`, `.env.*`, with a committed `.env.example` instead).
- Verify none of these are currently tracked: `git ls-files | grep -E '(\.DS_Store|\.env|^dist/|^build/)'`. Remove any with `git rm --cached`.
- No complete builds or intermediates in the repo, including vendored copies of built artifacts or dependencies. Dependencies and build outputs should be fetched or produced at build time.
- Remove large binaries and unneeded files.

### Step 5: README and LICENSE

- **README** must cover: what the project is and why it exists, installation, a minimal usage example, how to build and test, and where to get help or report issues. Make sure every command in it actually works from a fresh checkout.
- **LICENSE** must exist at the repo root. If the user has not specified one, suggest one and explain the tradeoff:
  - **MIT**: permissive, minimal obligations
  - **Apache-2.0**: permissive, with an explicit patent grant (a good default for corporate-origin code)
  - Confirm the choice with the user, and check that it is compatible with the licenses of dependencies and any copied code.
- Optionally recommend `CONTRIBUTING.md`, `SECURITY.md` (how to report vulnerabilities privately), and `CODE_OF_CONDUCT.md`, particularly for projects expecting outside contributors.

### Step 6: Documentation for libraries and tools

If the repo provides a generally available library or tool, ensure a `docs/` folder exists with usage guides, recommendations, and best practices (configuration, common pitfalls, security considerations, examples). Keep docs free of internal references (Step 4).

### Step 7: Build and release workflows

If the project can be built or published as a library, recommend a GitHub Actions workflow that builds (and tests) it. Workflows must be hardened:

- Least privilege: set top-level `permissions: contents: read` and grant extra permissions per job only when needed.
- Pin third-party actions to full commit SHAs, not mutable tags.
- Avoid running untrusted code: do not use `pull_request_target` with checkout of PR code, and never interpolate untrusted input (PR titles, branch names) directly into `run:` scripts.
- Do not expose secrets to forked PRs; prefer OIDC/trusted publishing over long-lived tokens for registry publishing.
- Trigger primarily on tag push (for releases) or standard push/PR (for CI).
- Lint workflows with `actionlint` and `zizmor` if available.

### Step 8: After publishing

Once the repo is public (and only with the user's confirmation):

- Enable Dependabot alerts and security updates, and add a `.github/dependabot.yml` for version updates (include the `github-actions` ecosystem).
- Enable secret scanning and push protection.
- For repos intended for multiple collaborators, enable branch protection on the default branch: require pull requests, required reviews, passing status checks, and block force pushes.
- Add a description, topics, and a link to docs in the repo settings.

## Final Review

Before the user publishes, report:

1. **Blockers**: secrets found, unclear license, internal or unpublished dependencies.
2. **Risks and warnings**: remaining internal-looking references, credentials needing rotation, third-party license concerns.
3. **Checklist status**: for each of Steps 2 through 7, done / needs user input / not applicable.

Treat scan results as discussion points with the user rather than automatic failures, since false positives are common. Do not push or change visibility yourself unless the user explicitly asks.

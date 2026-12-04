# Claude Code Skills

A collection of [Claude Code](https://claude.com/claude-code) skills. Each skill is a directory containing a `SKILL.md` file with frontmatter (`name`, `description`) and instructions that Claude follows when the skill is invoked.

## Skills

### `open-sourcing-repository-preparation`

Prepares an internal codebase for public release on GitHub. It walks through eight ordered steps:

1. **Clean workspace**: copy the tree into a fresh directory and make a single squashed initial commit with a public author identity.
2. **Scrub internal references**: find and remove internal emails, domains, codenames, usernames in paths, and flag internal or unpublished dependencies as release risks.
3. **Audit for secrets**: run leak detectors (`gitleaks`, `trufflehog`, `detect-secrets`) plus manual greps, and flag credentials that need rotation.
4. **Repository hygiene**: add a `.gitignore`, untrack build outputs and OS/editor files, and remove large binaries.
5. **README and LICENSE**: make sure both exist, with help choosing between MIT and Apache-2.0.
6. **Docs**: add a `docs/` folder for libraries and tools.
7. **Build and release workflows**: recommend hardened GitHub Actions (least privilege, SHA-pinned actions, no untrusted input).
8. **After publishing**: enable Dependabot, secret scanning, push protection, and branch protection.

It finishes with a Final Review reporting blockers, risks, and a per-step checklist. It never pushes or changes repository visibility unless you explicitly ask.

**Triggers on requests like:** "open source this repo", "prepare this repository for public release", "scrub this repo before publishing", "pick a license".

## Installation

Copy or symlink a skill directory into your skills folder:

```sh
git clone <this-repo-url> ~/src/skills
cp -R ~/src/skills/open-sourcing-repository-preparation ~/.claude/skills/
```

Use project-local `.claude/skills/` instead to scope a skill to one repository.

## Usage

Invoke a skill as a slash command, or let Claude pick it up from its description:

```
/open-sourcing-repository-preparation Review this folder for preparation as an open source repo.
```

## Contributing

Issues and pull requests are welcome. Add each new skill as its own directory with a `SKILL.md`, and list it in this README.

## License

[MIT](LICENSE)

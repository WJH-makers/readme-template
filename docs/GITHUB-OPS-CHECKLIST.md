# New Repository GitHub Ops Checklist

## Before first push

- [ ] README placeholders are replaced.
- [ ] `.gitignore` excludes caches, build outputs, local databases, logs, `.env`, and credentials.
- [ ] `.env.example` documents required configuration without real secrets.
- [ ] License status is explicit.
- [ ] Repository description and topics are set.

## GitHub files

- [ ] `.github/PULL_REQUEST_TEMPLATE.md`
- [ ] `.github/ISSUE_TEMPLATE/bug_report.yml`
- [ ] `.github/ISSUE_TEMPLATE/feature_request.yml`
- [ ] `.github/dependabot.yml`
- [ ] `.github/workflows/ci.yml` adjusted for the project.

## Security

- [ ] No secrets in commits, README, issues, screenshots, or workflow logs.
- [ ] GitHub secret scanning/dependency graph/Dependabot alerts enabled where available.
- [ ] Security reporting path documented.

## Release quality

- [ ] Quick start tested from a clean clone.
- [ ] CI passes.
- [ ] Screenshots or demo links are current.
- [ ] Known limitations are documented.

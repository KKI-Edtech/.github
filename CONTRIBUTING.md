# Contributing to KKI-Edtech

These rules apply to every KKI-Edtech repository unless the repository has its own CONTRIBUTING file.

## Workflow

1. Open or pick an issue and add it to the [KKI Engineering Roadmap](https://github.com/orgs/KKI-Edtech/projects/1).
2. Create a branch from `main`: `feat/<short-name>`, `fix/<short-name>` or `chore/<short-name>`.
3. Open a pull request into `main`. Production repositories do not accept direct pushes, force pushes or branch deletion on `main`.
4. All required checks (CodeQL, Semgrep, tests) must pass before merge.

## Rules

- Never commit secrets, keys or `.env` files. Use repository or environment secrets.
- Never put real student, guardian or staff data in code, tests, issues or screenshots. Use clearly fake test data marked [VERIFY]. Personal data is protected by Saudi Arabia's PDPL.
- Write "guardian" (ولي الأمر), never "parent", in user-facing text.
- Interfaces are bilingual (Arabic and English): one language per field, no mixed text.
- Keep dependencies current; Dependabot and Renovate pull requests are reviewed weekly.

## Security

Report vulnerabilities privately as described in [SECURITY.md](SECURITY.md).

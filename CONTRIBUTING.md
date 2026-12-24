# Contributing

Thank you for helping to improve this project. Small fixes, documentation and new ideas are all useful.

## Before you start

- Check [known issues](docs/known-issues.md) and the [open issues](https://github.com/SatenderKumar3024/Empowering-Organizations-with-Cloud-Security-SIEM-IAM-and-Threat-Detection/issues).
- For a larger change, open an issue first so the approach can be agreed.
- The project is currently "all rights reserved". If that affects your contribution, ask in an issue before you begin.

## Set up

Follow the [quick start](README.md#quick-start), then create a branch from your fork:

```bash
git switch -c fix/short-description
```

## Check your change

There are no automated tests yet, so please check by hand:

1. Run `pnpm build`. It should finish without new warnings.
2. Run `pnpm exec tsc --noEmit`. It currently reports 17 errors. Do not add more.
3. Open the affected pages in light and dark mode, and at a phone-sized width.

## Guidelines

- Use pnpm, and commit `pnpm-lock.yaml` if dependencies change.
- Label simulated data clearly. Do not describe a feature as live unless it is.
- Never commit passwords, API keys or real incident data.
- Give a source for new control mappings, including the framework version.

## Commit messages

Use [Conventional Commits](https://www.conventionalcommits.org/):

| Prefix | Use for | Example |
|:--|:--|:--|
| `feat:` | New functionality | `feat: add ransomware playbook` |
| `fix:` | Bug fixes | `fix: correct sidebar hook import` |
| `docs:` | Documentation | `docs: explain PDF generation` |
| `chore:` | Maintenance | `chore: update Next.js` |

## Reporting a security problem

Do not post details in a public issue. Email [satenderkumar.analyst@gmail.com](mailto:satenderkumar.analyst@gmail.com) instead.

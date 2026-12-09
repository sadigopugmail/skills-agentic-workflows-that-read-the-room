# GitHub Info

## Mona's editorial angle

Mona's website focuses on practical GitHub guidance backed by official references from:

- docs.github.com
- github.blog
- github.blog/changelog

## Current homepage themes

- GitHub collaboration basics: repositories, branches, pull requests, and merges.
- GitHub Copilot as an AI coding assistant across the IDE, CLI, and GitHub.
- GitHub Actions as the automation layer behind repository workflows.
- Recent GitHub Blog and Changelog stories worth watching.

## GitHub highlights

_Updated December 9, 2026._

### Latest from the GitHub Blog

- **Copilot Fusion is becoming a practical agent orchestrator.** It selects models, workflows, and reasoning effort for each task, according to GitHub's benchmark write-up.
- **Repository security can start from the command line.** The new `gh secure` extension applies core security settings to a public repository in one pass.
- **Copilot code review now uses multiple AI reviewers.** Independent reviewers are designed to surface more defects while reducing duplicate or noisy findings.
- **Agent skills are portable building blocks.** Teams can keep repeatable engineering guidance in reviewable files while the host agent still supplies its own tools, permissions, and project context.

Source: [The latest GitHub Blog posts](https://github.blog/latest/)

### Important Changelog updates

- **Secret scanning for Actions workflow logs is generally available**, helping teams detect exposed credentials in workflow output.
- **Dependabot self-hosted runners will require Docker 23 or newer.** Update affected runner hosts before adopting newer Dependabot runner support.
- **Repository code coverage is available in public preview**, with new upload validation to flag malformed coverage report formats.
- **Pull request overview improvements are rolling out**, including updates for comments, reviews, and the in-product change summary.
- **Copilot code review can scan for dependency vulnerabilities and license compliance**, bringing software-supply-chain checks into the review workflow.
- **Copilot usage metrics now include pull request activity and per-model token details**, giving administrators more visibility into adoption and cost.
- **SHA-256 Git repositories are in public preview**, expanding support beyond SHA-1 object identifiers.

Source: [GitHub Changelog](https://github.blog/changelog/)

### Awesome Copilot workflows to explore

- **Daily Issues Report:** creates a weekday issue summary covering new, resolved, and stale work.
- **OSPO Organization Health Report:** produces a weekly organization report with merge-time trends, stale work, active repositories, and contributor highlights.
- **OSS Release Compliance Checker:** reviews release readiness, required community files, security settings, licenses, and key risks before publishing a repository as open source.
- **Relevance Check:** lets maintainers run `/relevance-check` on an issue or pull request and receive a concise, evidence-based recommendation.
- **Weekly Comment Sync:** compares recent code changes with comments and README snippets, then proposes text-only fixes in a draft pull request.

Source: [Awesome Copilot workflows](https://awesome-copilot.github.com/workflows/)

These workflows are examples rather than one-click defaults: review their triggers, permissions, tools, and safe outputs before adapting them to a repository.

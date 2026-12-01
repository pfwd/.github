# .github

Default community health files for every repository owned by pfwd.

## Issue forms

[.github/ISSUE_TEMPLATE/](.github/ISSUE_TEMPLATE) holds the default issue forms:

- **[Bug report](.github/ISSUE_TEMPLATE/bug_report.yml):** what happened and what should have, steps to reproduce, date and time, environment, frequency, severity, version, logs and screenshots. Labelled `bug`.
- **[Feature request](.github/ISSUE_TEMPLATE/feature_request.yml):** summary, scope, out of scope, Gherkin acceptance criteria, testing steps, technical notes, security and privacy, and dependencies. Labelled `enhancement`.

GitHub uses them in any repository that has no `.github/ISSUE_TEMPLATE` folder of its own. **A repository's own folder replaces all of them**, not just the files with the same name: a repository that overrides one form must carry every form it wants.

Issues created from the command line (`gh issue create --body ...`) don't use forms; give them the same `### Heading` sections so they read the same.

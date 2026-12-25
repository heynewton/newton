## Dependency updates and security checks

**Prompt**

```text
suggest improve automatic security checks and pr with tools like dependabot
```

*Choice*: Open newton PR

**What Claude did**

- Reviewed the workflows, the repo settings and `npm audit` (no known vulnerabilities). Secret scanning, push protection, CodeQL and Dependabot security updates were already on; nothing scheduled ordinary updates or checked a PR's new dependencies.
- Added `.github/dependabot.yml`: grouped weekly npm updates with a week's wait, grouped security fixes, and monthly updates of the GitHub Actions.
- Pinned every action to a commit SHA, at the version its tag pointed to.
- Added a `dependency-review` job to CI that fails on high and critical vulnerabilities, and documented all of it in `docs/process.md`.

**What changed along the way**

- Monthly action updates will edit `dev-database.yml`, which triggers its dry run against dev. Dependabot gets no secrets, so the run would have failed as Deploy did in #180. It now skips those runs the same way.
- Auto-merge was left out: CI isn't a required check on `main`, so nothing would hold back a broken update.

**Pull request:** [#182](https://github.com/heynewton/newton/pull/182)

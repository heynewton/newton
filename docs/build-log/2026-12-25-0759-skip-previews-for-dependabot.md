## Skip previews for Dependabot PRs

**Prompt**

```text
check repo status
```

```text
Fix Dependabot deploys
```

**What Claude did**

- Checked the repo: `main` was green, but the `deploy` check had failed on all five open Dependabot PRs.
- Read the job logs. All five stopped at `vercel link` with an empty `VERCEL_TOKEN`: GitHub doesn't give Actions secrets to runs that Dependabot starts.
- Made the Deploy workflow skip those runs, as it already does for forks, and updated the previews section of `docs/process.md` and the hosting row of `docs/architecture.md`.

**What changed along the way**

- The condition looks at who started the run, not who opened the PR, because that is what decides access to secrets. A maintainer who pushes to a Dependabot branch still gets a preview.
- Adding the Vercel token to Dependabot's own secrets would also have worked, but it would let a just-published dependency run its code next to the token that also deploys production.

**Pull request:** [#180](https://github.com/heynewton/newton/pull/180)

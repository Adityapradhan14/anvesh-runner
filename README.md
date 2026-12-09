# anvesh-runner

Runs [Anvesh](https://github.com/urmi-labs/anvesh) on GitHub Actions from a public repo, so runs use no paid
Actions minutes. Config and state live in a private repo; this repo holds only the workflow.

- Config: the private repo's `main` branch (profile.yaml, settings.yaml, sources.yaml, filters.yaml, requirements.txt)
- State: the private repo's `state` branch, read and pushed with a deploy key (secret `DATA_DEPLOY_KEY`)
- Other secrets: `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`, `ADZUNA_APP_ID`, `ADZUNA_APP_KEY`
- Public log: the summary line (counts only) and the names of failing sources. The full log is saved as
  `last_run.log` on the private state branch.
- Started by an external scheduler through `workflow_dispatch`. Only people with write access can start it, and
  forks never receive the secrets.

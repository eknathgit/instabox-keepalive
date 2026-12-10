# instabox keepalive

A GitHub Actions workflow that keeps the instabox sandbox active and checks its
app every 25 minutes.

It has to run outside the sandbox: a stopped VM cannot wake itself, so the ping
comes from a GitHub-hosted runner.

## Schedule

```yaml
cron: "0,25,50 * * * *"
```

GitHub cron is UTC and cannot express an exact 25-minute interval (25 does not
divide 60). Firing at `:00`, `:25` and `:50` means the gap never exceeds 25
minutes, with a short 10-minute wrap at the hour.

## What it does

1. Reads the tokenized app URL from the `KEEPALIVE_URL` repository secret.
2. Derives `/healthz` from it and requests it.
3. Fails the run (visible in the Actions tab) unless it gets HTTP 200.

The URL never appears in the workflow file or logs.

## Setup

```bash
# one-time, if the secret is missing
gh secret set KEEPALIVE_URL --repo OWNER/instabox-keepalive
# paste: https://8080-....instabox.tech/?_token=...
```

Then:

```bash
gh workflow run keepalive.yml --repo OWNER/instabox-keepalive
gh run list --workflow keepalive.yml --repo OWNER/instabox-keepalive
```

Scheduled workflows only run from the **default branch**.

## Caveats

- GitHub often delays scheduled runs by a few minutes under load; this is a
  keep-alive, not a precise timer.
- In a **public** repo, scheduled workflows are disabled after 60 days without
  repository activity. Re-enable from the Actions tab if that happens.
- Public repos get unlimited Actions minutes on the Free plan; private repos do
  not (3 runs/hour is roughly 2,160 minutes/month).
- The `_token` is a secret. Never commit it, echo it, or put it in the workflow.

## Rotation

If the URL token is rotated, update the secret:

```bash
gh secret set KEEPALIVE_URL --repo OWNER/instabox-keepalive
```

## Local fallback

The Windows task `Instabox LLM Keepalive` still runs every 25 minutes. Once this
workflow is confirmed, disable it with:

```powershell
Disable-ScheduledTask -TaskName 'Instabox LLM Keepalive'
```

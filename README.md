# Shared GitHub Actions

This repository contains account-wide defaults and reusable automation for `mynameistito` projects.

## Deployment report action

Use `.github/actions/deployment-report@main` to report an Alchemy or Cloudflare Worker deployment to GitHub. The action supports four modes:

- `create`: creates an environment deployment and marks it in progress. Capture the `deployment-id` output.
- `complete`: marks the deployment successful or failed and links the Worker and Cloudflare logs.
- `comment`: creates or updates one stage-specific pull request comment. Failed deployments remain visible and use the committed Alchemy logo.
- `cleanup`: marks preview deployments inactive and deletes them after a pull request closes.

The caller must grant `deployments: write` for create, complete, and cleanup, and `pull-requests: write` for comments. Cloudflare credentials remain in the consuming repository; the action only receives the account ID needed to construct a logs URL.

Example:

```yaml
- uses: mynameistito/.github/.github/actions/deployment-report@main
  id: create
  with:
    mode: create
    stage: ${{ env.STAGE }}
    worker-name: fxinstagram
    deployment-sha: ${{ env.DEPLOYMENT_SHA }}
```

Pin the action to a full commit SHA. Include the corresponding release in a comment, for example `@<sha> # v1.0.0`, and update that SHA when a new release is published.

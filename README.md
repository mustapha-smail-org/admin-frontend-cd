# admin-frontend-cd

Desired deployment state for the `admin-frontend` service (the Paname Spot back
office on `admin.panamespot.fr`). No application code here: it declares which
immutable image digest runs in production and delegates the mechanics to
[`deployment-workflows`](https://github.com/mustapha-smail-org/deployment-workflows).
Production only: there is no staging back office.

## Layout

```
service.yaml                  Image repository + health-check configuration
environments/
  production.yaml             Updated by deploy.yml on each release tag
.github/
  CODEOWNERS                  Requires review for production.yaml
  workflows/deploy.yml        Updates desired state, calls deploy-vps.yml
```

## Runtime config

All config is env vars on the VPS, set in `platform-infrastructure`:
`environments/prod/secrets/admin-frontend.env` (secrets, `chmod 600`) and the
`admin-frontend` service in `docker-compose.yml` (fixed values). Nothing is
delivered from this repo.

## Required repo configuration

- **Variable** `AUTOMATION_APP_ID` and **secret** `AUTOMATION_APP_PRIVATE_KEY`
  (the `city-pulse-automation` App, which must be in the `main` ruleset bypass list).
- **Secrets** `VPS_HOST`, `VPS_USER`, `VPS_SSH_PRIVATE_KEY`, `VPS_KNOWN_HOSTS`.

## How deployments happen

A `vX.Y.Z` tag in `admin-frontend` runs `release.yml`, which dispatches
`deploy.yml` here with `environment=production` and the image digest.
`deploy.yml` commits `environments/production.yaml`, then `deploy-vps.yml` runs
`scripts/deploy-service.sh prod admin-frontend <digest>` on the box, which
health-gates on `/healthz` and rolls back on failure.

## Rollback

Run `deploy.yml` (`workflow_dispatch`) with the previous digest from
`git log -p environments/production.yaml`. No rebuild happens.

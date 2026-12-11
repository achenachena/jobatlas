# Production deployment

## Where things run

| Part | Location |
| --- | --- |
| Web | Vercel project (`VERCEL_PROJECT_ID`, `VERCEL_ORG_ID`), https://jobatlas-eight.vercel.app |
| API | https://jobatlas.98-82-38-252.sslip.io (Caddy, automatic TLS); the web reaches it on its own origin through the `/api` rewrite in `apps/web/vercel.json` |
| Server | EC2 (`DEPLOY_INSTANCE_ID`), us-east-1, t3.small (CPU credits `standard`), Ubuntu, IPv4 only |
| Source on server | `/home/ubuntu/jobatlas` (git checkout, detached at the released SHA) |
| Server config | `/home/ubuntu/deploy/.env` (`POSTGRES_PASSWORD`, `JOBATLAS_ENV`, `CORS_ORIGINS`, `ATLAS_USER_AGENT`, `API_DOMAIN`); never committed |
| Stack | `infra/compose.prod.yaml`, Compose project `jobatlas` |
| Data | Docker volumes `jobatlas_pgdata` (database) and `jobatlas_caddy_data` (TLS certificates) |
| Backups | daily EBS snapshots of the data volume (DLM `policy-039025122315103da`, 08:00 UTC, last 14 kept); manual `pg_dump` files in `/home/ubuntu/backups/` |

The instance has an Elastic IP (98.82.38.252, `eipalloc-0e13318495a96bee6`), so it keeps its
address across stop and start. Should the address ever change, update the API domain in `.env`,
the `/api` rewrite in `apps/web/vercel.json` and the `API_URL` GitHub variable.

## How a release works

`.github/workflows/deploy.yml` runs after `ci` passes on `main` (or when dispatched for a full
SHA whose `ci` succeeded). One run releases one pinned commit, and only the components that
changed since that component's last successful release:

| Changed since the last release of each component | Release |
| --- | --- |
| Web only (`apps/web`, `packages/api-client`) | Stage web, check the live API contract, promote web. No AWS, no migrations. |
| API only (`backend`, `infra/compose.prod.yaml`, `infra/Caddyfile`) | Deploy API over SSM, readiness. No web build. |
| Both, or a file of unknown kind | Stage web, deploy API, readiness, check the contract, promote web. |
| Docs, CI, tests, local-only Docker files | Nothing. |

The `plan` job compares the commit with the last successful release of each component,
recorded as GitHub deployments (environment `production`, task `release:web` or
`release:api`) written only after that component went live; a failed step records nothing. A
component with no record is released; a recorded commit that a rewritten `main` no longer
contains is fetched by SHA and compared as usual. The steps:

1. Web: build once and stage it on Vercel (not live).
2. API: temporary AWS credentials through GitHub OIDC (role `jobatlas-github-deploy`); over SSM,
   check out the commit on the server and `docker compose up -d --build` (the `migrate` service
   applies migrations before the API starts); `GET /api/v2/health/ready` must return 200.
3. Web: regenerate the API types from the live `/api/v2/openapi.json` with the pinned
   generator; they must equal `packages/api-client/schema.d.ts`, or the web is not promoted.
4. Web: promote the staged build.

Paths only show what changed, not that the live API supports the web. A web change that needs
a new endpoint or field must ship with the backend change and the regenerated
`packages/api-client/schema.d.ts`; step 3 refuses a web-only release whose API types do not
match the live API.

Only one release runs at a time. A run stops at the first failing step; the step name says
which stage failed, and the web stays on the previous build until its promotion. An automatic
run whose commit is no longer the head of `main` does nothing. Vercel Git deploys of `main`
are disabled in `apps/web/vercel.json`, so the web never goes live outside this workflow.

GitHub environment `production` holds `VERCEL_TOKEN` (secret) and the variables
`VERCEL_ORG_ID`, `VERCEL_PROJECT_ID`, `AWS_DEPLOY_ROLE_ARN`, `DEPLOY_INSTANCE_ID`, `API_URL`.
No long-lived AWS key exists. IAM:

- `jobatlas-github-deploy`: must trust this repository and the production environment using
  `repo:achenachena@22982277/jobatlas@1417366149:environment:production`; may only run
  `AWS-RunShellScript` on this instance and read the result.
- `jobatlas-ec2-ssm` (instance profile): `AmazonSSMManagedInstanceCore`, so the SSM agent can register.

Release or re-release a specific commit (also the rollback path, see below):

```sh
gh workflow run deploy -f sha=<full commit sha>
```

## Shell access

Only through SSM: the security group opens 80 and 443, never 22. It needs the AWS CLI with
the Session Manager plugin (`brew install --cask session-manager-plugin`):

```sh
aws ssm start-session --region us-east-1 \
  --target "$(gh variable get DEPLOY_INSTANCE_ID --env production)"
sudo -iu ubuntu
```

Useful commands on the server (as `ubuntu`, in `~/jobatlas`):

```sh
alias dc='docker compose --env-file ~/deploy/.env -f infra/compose.prod.yaml'
dc ps
dc logs -f --tail=100 api worker scheduler
dc exec worker jobatlas atlas-sync        # import new Job Bank months now
```

Never run `dc down -v`: it deletes the database and certificate volumes.

## Fresh database

```sh
dc stop scheduler worker
dc run --rm worker jobatlas atlas-cities
dc run --rm worker jobatlas atlas-groups               # metro groups (readiness needs them)
dc run --rm worker jobatlas atlas-sync --max-months 3   # first release quickly
dc run --rm worker jobatlas atlas-sync                  # then the remaining history
dc start worker scheduler
```

The full Job Bank history is about 3.8 million postings and takes hours on this instance.

City groups: every deploy's `migrate` step groups any city that has none, so the first deploy
and new catalogue entries need nothing manual (about 40 s plus re-scaling the kept releases,
a few minutes; it reads Statistics Canada's map service). After a change to the grouping rules,
run `dc run --rm worker jobatlas atlas-groups` once to regroup everything.

History overviews (the replay's data): every Job Bank release stores each occupation's 30-day
overview before it is published, and the `migrate` step adds any the current release lacks
(`jobatlas atlas-overviews`; a few seconds, nothing when present). Other keys are built on first
request and stored. They live in `atlas_overviews` and go with their release.

## Monitoring

`.github/workflows/monitor.yml` runs every three hours (and on demand) through the site's
`/api` rewrite: `/health/ready` must answer and neither dataset may be overdue
(`Capabilities.stale`: Job Bank more than 46 days past its data, Employer boards more than
2 days, i.e. the hourly sweeps have stopped). A failed run is the alert; GitHub emails it to
the account that last changed the schedule. GitHub pauses scheduled workflows in a repository
with no activity for 60 days; re-enable it on the Actions page if that happens.

## Backup and restore

Every day at 08:00 UTC a Data Lifecycle Manager policy snapshots the instance's only volume
(system and database together; tag `jobatlas-backup=daily`) and keeps the last 14. Employer
boards history cannot be fetched again once postings close, so these snapshots are its only
copy. To return the whole server to a snapshot (the instance reboots; data written since is
lost):

```sh
aws ec2 describe-snapshots --region us-east-1 --owner-ids self \
  --filters Name=tag:Name,Values=jobatlas-daily --query 'Snapshots[].[SnapshotId,StartTime]'
aws ec2 create-replace-root-volume-task --region us-east-1 \
  --instance-id i-0ab4772542d5a3371 --snapshot-id <snapshot id>
```

Also back up before any release with an irreversible migration:

```sh
f=~/backups/jobatlas-$(date -u +%Y%m%dT%H%MZ).dump
docker exec jobatlas-db-1 pg_dump -U jobatlas -d jobatlas -Fc > "$f" && sha256sum "$f"
```

Copy it off the server and compare the checksum; `pg_restore --list <file>` confirms it is
readable.

Restore (replaces the current database):

```sh
dc stop api worker scheduler
docker exec -i jobatlas-db-1 pg_restore -U jobatlas -d jobatlas --clean --if-exists < <file>
dc start api worker scheduler
```

## Rollback

- No migration since the target commit: `gh workflow run deploy -f sha=<previous sha>`; only
  the components that differ from the target are redeployed.
- A migration since then that the old code cannot read (for example `0015` drops the v1 tables):
  restore the backup taken before that release, then release the old commit. Rolling back only
  the web leaves it talking to an API it does not match.

## Agent release instructions

Read this runbook before releasing, including frontend-only changes. Use only the unified
`deploy` workflow; do not run an independent Vercel production deployment or promote a
build separately. Deploy an explicitly selected, committed SHA whose existing CI succeeded.
Do not include unrelated uncommitted work. Follow the run to completion and report the run
URL, released SHA and outcome; dispatching the workflow is not a successful release.

Diagnose the first failed step from `gh run view <run-id> --log-failed` before changing
credentials or infrastructure. Do not add duplicate tests, builds or release gates to
troubleshoot a failed deployment.

For `Could not retrieve Project Settings` with the pinned Vercel CLI 48.9.0:

- This message wraps HTTP 403 with `forbidden` or `team_unauthorized`; it does not prove a
  missing project (404) or a successful CLI login.
- Verify the project and team IDs against Vercel, and the variables in GitHub environment
  `production`. Access through a Vercel connector is separate from the workflow token.
- If the IDs are correct, the owner must provide a token authorized for the project's team
  (`achenachena's projects`) and save it in the `production` environment:

  ```sh
  gh secret set VERCEL_TOKEN --repo achenachena/jobatlas --env production
  ```

  Never ask for the token in chat, print it, commit it, or attempt to read it back from GitHub.
  Deleting `.vercel`, creating a new project, or opening SSH access does not repair a token's
  permissions.
- Once the secret is updated, rerun the failed release if it still targets the intended
  commit and workflow. Otherwise dispatch the unified workflow for the intended full SHA.
- If staging fails, SSM and promotion have not run. If the backend deployed but promotion
  failed, investigate that partial release; do not blindly roll back only one component.

For `Not authorized to perform sts:AssumeRoleWithWebIdentity`, inspect the AWS role trust
policy and GitHub's actual OIDC subject format before changing permissions:

```sh
gh api repos/achenachena/jobatlas/actions/oidc/customization/sub
aws iam get-role --role-name jobatlas-github-deploy --query Role.AssumeRolePolicyDocument
```

On 2026-10-16 this repository has `use_immutable_subject=true` and prefix
`repo:achenachena@22982277/jobatlas@1417366149`. The old name-only prefix in an AWS trust
policy will not match. The environment suffix must also match the actual claim, including
case. CloudTrail confirmed the workflow emits lowercase `environment:production`, despite
the environment API reporting `Production`; the trust policy was corrected to that exact
immutable subject on 2026-10-16. Preserve exact repository and
environment restrictions rather than widening the subject to a wildcard. A local AWS login
is needed to repair IAM, but its expiry does not cause GitHub's OIDC failure.

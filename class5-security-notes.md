# Class 5 - Container security and CI checks

## Step 1 - Unsafe settings in insecure-compose.yaml

Diff: `Evidence/class5-step1-hardening-diff.txt` (`git diff --no-index insecure-compose.yaml compose.yaml`)

- `user: "0"` - web runs as root. If someone exploits the app they are root inside the container.
- `privileged: true` - gives the container almost full access to the host (all capabilities, host devices). A container escape becomes easy.
- `DB_PASSWORD` and `MYSQL_ROOT_PASSWORD` written directly in the yaml - anyone who reads the repo gets the DB passwords.
- `ports: ["8000:8000"]` - binds on all interfaces (0.0.0.0), so the app is reachable from the whole network, not just my machine.
- `ports: ["3306:3306"]` on db - MySQL is exposed outside Docker. Nothing needs to reach it except web.
- No healthcheck / depends_on, no volume, no memory or cpu limit.

## Step 2 - Safer settings and trade-offs

What compose.yaml does instead:

| Unsafe | Safer | Trade-off |
|---|---|---|
| `user: "0"` | non-root user `10001` from the Dockerfile | app can't bind ports < 1024 or write outside its own files |
| `privileged: true` | `cap_drop: [ALL]`, `no-new-privileges:true` | tools that need extra capabilities (ping, strace...) won't work in the container |
| passwords in yaml | `${DB_PASSWORD:?...}` from `.env` (gitignored), `.env.example` with placeholders | everyone has to create their own `.env` before `docker compose up` |
| `8000:8000` | `127.0.0.1:8000:8000` | can't open the app from another device on the network |
| db `3306:3306` | no port on db, only reachable as `db` on the compose network | can't connect with a DB client from the host, need `docker compose exec db mysql ...` |
| writable filesystem | `read_only: true` + `tmpfs: [/tmp]` | can't write anywhere except `/tmp`, so no hot-fixing files inside the container |
| no limits | `mem_limit: 256m`, `cpus: 1.0` | app could get OOM killed under heavy load |

App still works with these controls: `Evidence/class5-step2-healthy-app-hardened.txt`
- `/health` -> 200 `{"status":"ok"}`
- `/db-time` -> 200 with `database_time`
- `id` in web -> `uid=10001(appuser)`
- `touch /app/test.txt` -> `Read-only file system` (the trade-off), `touch /tmp/test.txt` works
- `docker inspect` -> `Privileged=false`, `CapDrop=[ALL]`, `ReadonlyRootfs=true`, `no-new-privileges:true`

## Step 3 - Scan findings triage (scan-findings.csv)

| Finding | Decision | Reason | Owner |
|---|---|---|---|
| SYNTHETIC-1 HTTP parser (critical) | Fix now, block release until patched | reachable from public requests and a patched version exists, so no reason to wait | app developer (bump the dependency + rebuild image) |
| SYNTHETIC-2 build-only compiler (high) | Verify, then fix or close | only reported in the build stage. If it's not in the runtime image it can't be exploited at runtime. Check the final image; if it's there, remove it (multi-stage build / slim base) | DevOps / whoever owns the Dockerfile |
| SYNTHETIC-3 optional library (medium) | Investigate, accept temporarily with a review date | no patch and reachability unknown. Check if we actually import/use it; if not, remove it. If yes, track it and re-check when a patch comes out | app developer, security reviews the decision |

## Step 4 - Failing then passing CI run

Workflow: `.github/workflows/ci.yml` ("Test and publish Flask", the version shown in class).

- runs on every pull request and on push to `main`
- `permissions: contents: read`, so the job can only read the repo
- `actions/checkout` is pinned to a commit SHA instead of a tag, so it can't change under us
- creates a venv, installs `requirements.txt` and runs `python -m unittest discover -s tests -v`
- tests are in the `tests/` folder (`tests/test_app.py`)

Done on the branch `class05-security-ci` with pull request #4:
https://github.com/itz-sajjad/devops-class02-config-validator/pull/4

- Failing run (#6), commit `029641f`, changed the expected version in `tests/test_app.py` to `"v99"`:
  https://github.com/itz-sajjad/devops-class02-config-validator/actions/runs/48529771526
  The test step failed with `AssertionError: 'v2' != 'v99'` (see `Evidence/class5-step4-test-failure-output.txt`).
- Passing run (#7), commit `4098657`, put back `CODE_VERSION`:
  https://github.com/itz-sajjad/devops-class02-config-validator/actions/runs/48530193639
  All steps green.

First try (before the workflow from class, tests were still in the root): failing run
https://github.com/itz-sajjad/devops-class02-config-validator/actions/runs/48513893605 and passing run
https://github.com/itz-sajjad/devops-class02-config-validator/actions/runs/48514102671

## Step 5 - Secret and variable in the pipeline

In the repo: Settings > Secrets and variables > Actions

- secret `DEMO_SECRET` (test value, not a real password)
- variable `APP_ENV` = `ci`

Added a step `Show secret and variable` in `ci.yml` that echoes both.
In the log the variable is printed in clear text, the secret is shown as `***`.

Run (#9): https://github.com/itz-sajjad/devops-class02-config-validator/actions/runs/48531391922

Screenshots: `Evidence/class5-step5-repo-secret.png`, `Evidence/class5-step5-repo-variable.png`,
`Evidence/class5-step5-secret-and-variable-log.png`

## Step 6 - Deploy job: push the image to Docker Hub

New job `deploy` in `ci.yml`:

- `needs: test`, so it only runs if the tests passed
- builds the image from the `Dockerfile` and tags it with the commit sha (`github.sha`),
  so every image points to the exact commit it was built from
- logs in with `docker/login-action` (official Docker action, pinned to a commit SHA)
- pushes the image to Docker Hub
- removes the local copy, pulls it back from Docker Hub and prints the digest (`sha256:...`)

Login settings (Settings > Secrets and variables > Actions):

- variable `DOCKERHUB_USERNAME`, not sensitive, so it's a variable (also keeps it readable in the logs)
- secret `DOCKERHUB_TOKEN`, an access token (Read & Write) instead of the account password,
  can be revoked any time without changing the password

Run (#11, commit `01e3b69`), `test` then `deploy` both green:
https://github.com/itz-sajjad/devops-class02-config-validator/actions/runs/48540680960

Screenshots: `Evidence/class5-step6-pipeline-test-and-deploy.png`, `Evidence/class5-step6-deploy-job-steps.png`,
`Evidence/class5-step6-dockerhub-image.png`, `Evidence/class5-step6-image-digest.png`

Result of run #11:

- image: `sajjadscontainers/epita-flask:d43eb5c73c6dc84ca778d1fc348088d43efcac64`
- digest: `sha256:78d7aa9a4291a5f8c6ccc5d2c948c8732ae033704b1e2c6241cc2fc32448ab54`
- same digest on Docker Hub for that tag (`78d7aa9a4291`), so the pulled image is the one we pushed
- the tag is not `01e3b69` because on a pull request `github.sha` is the merge commit GitHub
  makes for the PR (branch + main), not the last commit of the branch

The tag is the commit sha, the digest is the hash of the image content. A tag can be moved to
another image, the digest can't, so the digest is what proves which image was pushed.

- variable: for normal config (not sensitive), visible to anyone who can read the logs
- secret: encrypted, never shown again after saving, GitHub masks it in the logs
- in a real project we don't echo secrets at all, masking only works on the exact value
  (for example a base64 version of it would not be masked)
- secrets are not given to workflows from forks

# DevOps Labs

## Class 2 - Configuration Validator

Python script (`validator.py`) to check `.env` files before deployment so bad configs or missing passwords stop with exit code `1`.

### Rules checked
- `APP_PORT`: integer between 1024 and 65535
- `DEBUG`: must be `false`
- `DB_HOST`: required and non-empty (`dbhost` is ignored)
- `DB_PASSWORD`: required and non-empty (value is never printed in error messages)

### Commands to test
```powershell
python validator.py valid.env.example
$LASTEXITCODE

python validator.py messy.env
$LASTEXITCODE

python validator.py bad-port.env.example
$LASTEXITCODE

python validator.py missing-host-and-debug.env.example
$LASTEXITCODE
```

## Class 3 - Docker Image vs Container (Flask App)

Screenshots are in the `Evidence/` folder.

- **Step 1 (Prediction):** `docker build` reads `Dockerfile` to create a Python 3.12 image, installs dependencies from `requirements.txt`, creates non-root user `appuser` (`uid 10001`), copies `app.py`, and runs Gunicorn on port 8000.
- **Step 2 & 3 (v1 & UID):** Built `epita-flask:v1` (`dfca4317f8fe`) and ran it on port 8000. Checked `/`, `/version`, `/health`, container logs, and `id` (`uid=10001(appuser)` so the app does not run as root).
- **Step 4 & 5 (v2 on port 8001):** Updated `CODE_VERSION` and `GREETING` in `app.py` to `v2`, built `epita-flask:v2` (`f7d441efe05a`), and ran it on host port 8001 (`-p 8001:8000`). Both containers ran at the same time returning their own version and greeting.
- **Step 6 (Cache & Cleanup):** During the `v2` build, `COPY requirements.txt` and `RUN pip install` used `CACHED` layers because `requirements.txt` did not change (cache hit), while `COPY app.py` ran again because `app.py` changed (cache miss). Removed test containers with `docker rm -f`.
- **MySQL container test:** Ran `mysql:8.4` on port 3306 and connected the Flask `v2` container to it with env variables to verify `/db-time`.

## Class 4 - Docker Compose, DB Troubleshooting & Restore

Screenshots for each step are in `Evidence/`.

- **Step 1:** Started the stack with `docker compose up -d --build` and verified `/db-time` returns `database_time`.
- **Step 2 (`DB_HOST=localhost`):** Inside the `web` container, `localhost` points to the `web` container itself, not the `db` container. Setting `DB_HOST=localhost` and recreating `web` makes `/db-time` fail with `503 database unavailable`, while `/health` still returns `200 ok`.
- **Step 3:** Changed `DB_HOST` back to `db` and recreated `web`. `/db-time` worked again (`200 ok`).
- **Step 4 (Volume persistence):** Inserted a test row in MySQL (`lab4_records`), recreated the `db` container (`docker compose up -d --no-deps --force-recreate db`), and verified the row was still there thanks to the `dbdata` volume.
- **Step 5 & 6 (Dump & Restore):** Dumped the `flask` database with `mysqldump`, restored it into a new `restore_exercise` database, and queried the restored row from `restore_exercise`.

## Class 5 - Container Security & CI

Details in `class5-security-notes.md`, evidence in `Evidence/class5-*`.

- **Step 1:** Compared `insecure-compose.yaml` with `compose.yaml` (root user, privileged, passwords in yaml, ports open on all interfaces).
- **Step 2:** Hardened settings in `compose.yaml`, app still returns `/health` and `/db-time` with non-root user, read-only filesystem and all capabilities dropped.
- **Step 3:** Triage of the 3 findings in `scan-findings.csv`.
- **Step 4:** GitHub Actions workflow in `.github/workflows/ci.yml`, tests in `tests/`. On pull request #4 (https://github.com/itz-sajjad/devops-class02-config-validator/pull/4): failing run https://github.com/itz-sajjad/devops-class02-config-validator/actions/runs/48529771526 , passing run after fix https://github.com/itz-sajjad/devops-class02-config-validator/actions/runs/48530193639

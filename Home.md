## Week 8: Data Observability and Backup Verification

**Sprint 4 | Due before Sprint 4 Review**

### Overview

In this lab, your team builds an automated backup pipeline for your PostgreSQL database, verifies that backups actually work under a simulated failure, and measures your recovery time against a defined target. You will provision a MinIO container as an S3-compatible backup destination, automate backups with restic using a GitHub Actions scheduled workflow, apply a retention policy, and simulate real data loss with a recovery drill. After completing this lab, you will have a working backup pipeline with a verified recovery procedure and a runbook documenting both.

### Learning Objectives

- Provision MinIO as an S3-compatible backup target using a Docker container
- Configure restic for PostgreSQL data volume backups to an S3-compatible backend
- Implement a retention policy using `restic forget --prune`
- Automate backups using a GitHub Actions scheduled workflow with cron syntax
- Execute a recovery drill and measure actual RTO against a stated target

### Prerequisites

- Week 7 complete: security controls applied, CI pipeline passing
- Application is running with data in the database

### Pulling This Week's Starter Content Into Your Team Repo

This repo (`inet4031-week08`) is instructor-provided starter/reference content for Week 8, not something you clone standalone. Pull only what you need into your team's single repo. The System Admin leads this step.

```bash
git clone https://github.com/INET4031-Labs/inet4031-week08.git temp-week08
rm -rf temp-week08/.git
mkdir -p week-8
mv temp-week08/week-8/. week-8/
cp -r temp-week08/docs/. docs/
cp temp-week08/scripts/check-week8.sh scripts/
rm -rf temp-week08
```

> **Why remove `temp-week08/.git` before copying anything in?** If you skip that step, you'd end up with a second, independent Git repository nested inside your team's repository. Git would track your team repo but ignore everything inside `temp-week08`, so none of the starter files would actually show up when you check `git status`.

`week-8/restic-env.sh` and `week-8/runbook.md` land in `week-8/` and still have `TODO` placeholders (credentials, measured values) for you to fill in -- they are starting points, not finished answers. `.github/workflows/backup.yml` is **not** provided -- you write it yourself in Part 3. `docs/` merges into your repo's root-level `docs/`.

---

### Part 1: Provision MinIO

> **Background:** MinIO is an open-source, S3-compatible object storage server. Running it as a Docker container gives you an S3 endpoint without cloud credentials. restic works identically whether the target is AWS S3 or a local MinIO instance.

**Step 1.** Create the directory for this week's files.

```bash
mkdir -p week-8
```

**Step 2.** Generate a MinIO password and save it to a credentials file.

```bash
export MINIO_ROOT_PASSWORD="$(openssl rand -base64 24)"
echo "MINIO_ROOT_USER=backup" >> week-8/.env.backup
echo "MINIO_ROOT_PASSWORD=${MINIO_ROOT_PASSWORD}" >> week-8/.env.backup
```

Add `week-8/.env.backup` to `.gitignore`.

**Step 3.** Start MinIO.

```bash
docker run -d --name minio \
  -p 9000:9000 -p 9001:9001 \
  -e MINIO_ROOT_USER=backup \
  -e MINIO_ROOT_PASSWORD="${MINIO_ROOT_PASSWORD}" \
  -v minio-data:/data \
  minio/minio server /data --console-address ":9001"
```

**Step 4.** Verify MinIO is running.

```bash
docker ps --filter name=minio
```

Expected: MinIO container with `Up` status.

**Step 5.** Create a backup bucket.

```bash
source week-8/.env.backup
docker run --rm --network host --entrypoint sh minio/mc:latest -c "
  mc alias set local http://localhost:9000 backup \"\${MINIO_ROOT_PASSWORD}\" &&
  mc mb local/backups
"
```

**Discussion (add to Google Doc):** MinIO provides an S3-compatible API. If you later wanted to move backups to AWS S3, what would change in your restic configuration? What would NOT change? Your backup target (MinIO) runs inside the same team container as your application - what class of failure would destroy both your application data AND your backups simultaneously? How would you redesign the backup target placement to survive that failure?

---

### Part 2: Configure restic Backups

**Step 6.** Install restic.

```bash
sudo dnf install -y restic
```

**Step 7.** Create `week-8/restic-env.sh` and also make sure to add it into your .gitignore. Source this file before running any restic commands.

```bash
export RESTIC_REPOSITORY="s3:http://localhost:9000/backups"
export AWS_ACCESS_KEY_ID=backup
export AWS_SECRET_ACCESS_KEY="${MINIO_ROOT_PASSWORD}"
export RESTIC_PASSWORD="changethispassword"
```

Replace `changethispassword` with a strong password your team generates and records somewhere safe. If this value is lost, your backups cannot be decrypted.

**Step 8.** Initialize the restic repository.

```bash
source week-8/restic-env.sh
restic init
```

Expected: `created restic repository <id> at s3:http://localhost:9000/backups`

**Step 9.** Take a test backup.

```bash
source week-8/restic-env.sh
sudo -E restic backup /var/lib/docker/volumes/week-2_db-data/_data --tag postgres --tag manual
```

**Step 10.** Verify the backup exists.

```bash
source week-8/restic-env.sh
restic snapshots
```

Expected: a table showing one snapshot with timestamp, tags, and path.

**Take a screenshot of `restic snapshots` showing at least one snapshot. Add it to your team's Google Doc.**

**Step 11.** Apply a retention policy.

```bash
source week-8/restic-env.sh
restic forget --prune \
  --keep-daily 7 \
  --keep-weekly 4 \
  --keep-monthly 3
```

**Discussion (add to Google Doc):** The retention policy keeps 7 daily, 4 weekly, and 3 monthly snapshots. If a corruption was introduced on day 1 and went undetected until day 10, could you recover clean data? What would you change to guarantee recovery from a corruption that old?

---

### Part 3: Automated Backups via GitHub Actions

**Step 12.** Add restic credentials as GitHub Actions secrets (Settings > Secrets > Actions):

- `RESTIC_REPOSITORY`
- `RESTIC_PASSWORD`
- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`

**Step 13.** Create `.github/workflows/backup.yml`.

```yaml
name: Scheduled Database Backup

on:
  schedule:
    - cron: '0 2 * * *'
  workflow_dispatch:

jobs:
  backup:
    runs-on: ubuntu-latest

    steps:
      - name: Install restic
        run: sudo apt-get install -y restic

      - name: Verify repository and prune old snapshots
        env:
          RESTIC_REPOSITORY: ${{ secrets.RESTIC_REPOSITORY }}
          RESTIC_PASSWORD: ${{ secrets.RESTIC_PASSWORD }}
          AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
          AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
        run: |
          restic snapshots
          restic forget --prune --keep-daily 7 --keep-weekly 4 --keep-monthly 3
```

**Discussion (add to Google Doc):** restic encrypts backups by default. You stored the encryption password as a GitHub Actions secret. What are the risks of this approach, and what would a production team do differently? The backup workflow runs at 02:00 UTC daily - what is your RPO based on this schedule? If the database is updated every 10 minutes, how much data is at risk in the worst case?

**Step 14.** Trigger the backup workflow manually from the Actions tab.

> **Why this workflow can't actually succeed here.** `RESTIC_REPOSITORY` points at `http://localhost:9000`, your team's private MinIO instance. GitHub-hosted runners (`runs-on: ubuntu-latest`) execute on GitHub's own cloud infrastructure, where `localhost` refers to that runner, not your machine. There is no way to reach a machine's private `localhost` from outside it. This isn't a credentials or config problem, it's a fundamental reachability limit. This is intentional on MinIO's part: it's meant to stay private and local, not exposed to the internet. In a real organization, this exact problem is why teams use a self-hosted runner (registered on infrastructure that *can* reach the private target) or run scheduled jobs from inside their own network instead of a public cloud runner. Triggering this workflow will fail at the `restic snapshots` step with a connection-refused error -- that failure is expected, not something to debug away.

**Take a screenshot of the workflow run failing at the `restic snapshots` step with a connection-refused error.** This confirms the workflow, YAML, secrets, and trigger are all correctly configured. The failure itself is the expected result given `RESTIC_REPOSITORY` points at a private, local-only address. Add the screenshot to your team's Google Doc.**

---

### Part 4: Recovery Drill

In order to go through this recovery drill, you will need to bring your Docker Compose stack up.
```bash
docker compose -f week-2/docker-compose.yml up -d
```

Give it a second, then confirm that it's healthy:
```
docker compose -f week-2/docker-compose.yml ps
```

**Step 15.** Record the row count before the drill.

```bash
docker compose -f week-2/docker-compose.yml exec db \
  psql -U appuser -d statustracker -c "SELECT COUNT(*) FROM incidents;"
```

Record in Google Doc under "Week 8 Recovery Drill."

**Step 16.** Take a fresh pre-drill backup.

```bash
source week-8/restic-env.sh
sudo -E restic backup /var/lib/docker/volumes/week-2_db-data/_data --tag postgres --tag pre-drill
```

**Step 17.** Start a timer/stopwatch to measure your RTO. Drop the incidents table.

```bash
docker compose -f week-2/docker-compose.yml exec db \
  psql -U appuser -d statustracker -c "DROP TABLE incidents;"
```

**Step 18.** Verify the data is gone.

```bash
curl http://localhost:8080/incidents
```

Expected: an error response.

**Take a screenshot of the application returning an error after `DROP TABLE`. Add it to your team's Google Doc.**

**Step 19.** Stop application components to avoid writes during restore.

```bash
docker compose -f week-2/docker-compose.yml stop flask nginx
```

**Step 20.** Restore the backup.

```bash
source week-8/restic-env.sh
sudo -E restic restore latest --target /tmp/restore --include /var/lib/docker/volumes/week-2_db-data/_data
```

**Step 20a.** Stop the database too (Step 19 only stopped `flask` and `nginx`. `db` must also be stopped before its data files can be safely replaced), then copy the restored data back into the live Docker volume, replacing what's currently there.
```bash
docker compose -f week-2/docker-compose.yml stop db
sudo rm -rf /var/lib/docker/volumes/week-2_db-data/_data
sudo cp -a /tmp/restore/var/lib/docker/volumes/week-2_db-data/_data /var/lib/docker/volumes/week-2_db-data/_data
```

**Step 21.** Restart the application.

```bash
docker compose -f week-2/docker-compose.yml up -d
```

**Step 22.** Verify the data is restored.

```bash
docker compose -f week-2/docker-compose.yml exec db \
  psql -U appuser -d statustracker -c "SELECT COUNT(*) FROM incidents;"
```

Row count should match the pre-drill value.

**Take a screenshot of the application returning the correct row count after restore. Add it to your team's Google Doc.**

**Step 23.** Stop the timer/stopwatch. Record elapsed time as your measured RTO.

**Discussion (add to Google Doc):** How did your measured RTO compare to the 15-minute target? If it was over, which step took longest and what would you change?

---

### Runbook: Write and Commit

Create `week-8/runbook.md`. Use this exact format. Both Week 8 and Week 9 use structurally identical runbooks.

```markdown
**Incident:** Database data loss recovery

**Symptom:** Application returns errors or empty results for incident queries. Row count in incidents table drops to zero or table is missing.

**Root Cause:** Table or data directory deleted. Confirmed by: SELECT COUNT(*) FROM incidents returns error "relation does not exist."

**Fix:**
1. Stop application containers to prevent writes: docker compose stop flask nginx
2. Identify the most recent clean snapshot: restic snapshots
3. Restore data directory: restic restore <snapshot-id> --target /tmp/restore
4. Copy restored data to the Docker volume path
5. Restart the application: docker compose up -d
6. Verify row count matches pre-incident count

**Measured Before/After vs. Stated Target:**
- Row count before incident: [your value]
- Row count after restore: [your value]
- RTO target: 15 minutes
- Actual RTO: [your measured time]
```

Commit:

```bash
git add week-8/
git commit -m "feat: add MinIO backup pipeline, restic config, and recovery runbook"
git push origin main
```

---

### Storage Check

```bash
df -h
docker system df
```

The MinIO data volume and restic repository both consume disk. Record and compare to your Week 6 baseline in your Google Doc under "Week 8 Storage Check."

---

### Validation Checks

**QAs:** While you're running through the validation checks, ensure that you are checking them off in the `qa-report-4.md` file in the docs/ directory of your repository and taking screenshots when necessary to put in your team's Google Docs.

#### Validation Check: MinIO Is Running

```bash
docker ps --filter name=minio --format "{{.Status}}"
```

Expected: `Up X minutes`

#### Validation Check: At Least One restic Snapshot Exists

```bash
source week-8/restic-env.sh && restic snapshots
```

Expected: at least one snapshot row.

#### Validation Check: Recovery Drill Succeeded

Row count before the drill matches row count after recovery. Both documented in Google Doc and runbook.

#### Validation Check: Check Script Passes

```bash
chmod +x ./scripts/check-week8.sh
./scripts/check-week8.sh
```

**Take a screenshot of `./scripts/check-week8.sh` passing. Add it to your team's Google Doc.**

---

### Deliverables

- `week-8/restic-env.sh` committed (credentials placeholdered or omitted)
- `.github/workflows/backup.yml` committed
- `week-8/runbook.md` committed using the required format
- Google Doc updated with recovery drill results (start time, end time, measured RTO, row count before and after)
- `./scripts/check-week8.sh` runs clean

**SCRUM Masters:** Before next week & the start of Sprint 5 with week 9's lab, fill out the sprint-4-retrospective and reflect with your team members on your team's work throughout the last two weeks in Sprint 4.

---

### Sprint Backlog: Preparing for Week 9

Before leaving today, the Scrum Master ensures the following tickets are open:

- Confirm the Week 5 Prometheus metric (container_cpu_cfs_throttled_periods_total) is still returning data before starting
- Seed the database with the Week 9 load dataset
- Run the baseline k6 smoke test and record results
- Run the ramped load test and diagnose both issues using the USE method
- Fix the CPU limit in infrastructure/flask.tf and the second identified issue, then re-measure
- Write the Week 9 runbook using the two-incident format
- Add a k6 load-test-gate job to the CI workflow
- Update Google Doc with Week 9 reflections and storage check

---
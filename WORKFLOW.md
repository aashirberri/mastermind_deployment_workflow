# Mastermind Deployment Workflow

## 1. Feature Development Workflow

### Create Feature Branch

```bash
git checkout -b feature/my-feature
```

* Never work directly on `prod`
* All development happens in the feature branch

---

## Daily Morning Rebase Workflow

```bash
git checkout prod
git pull

git checkout feature/my-feature
git rebase prod
```

If conflicts occur:

```bash
git add .
git rebase --continue
```

If branch was already pushed earlier:

```bash
git push --force-with-lease
```

---

# 2. Sandbox / Development Deployment Workflow

## Step 1 — Claim Sandbox Environment

* Open internal environment management application
* Check available/free sandbox instance
* Claim sandbox
* Click **Scale Up**

### What Scale Up Does

* Restarts/scales application pods/services
* Brings deployment environment online
* Wait until all services become healthy

---

## Step 2 — Enable Deployment Workflow

* Open GitHub repository
* Go to **Actions**
* Select workflow for claimed sandbox/environment
* Enable workflow if disabled

---

## Step 3 — Configure Deployment YAML

Inside repository:

```text
.github/
```

Find deployment YAML file:

```text
sandboxX.yml
```

Update branch name:

```yaml
branch: feature/my-feature
```

This determines which branch gets deployed.

---

## Step 4 — Trigger Deployment

Commit and push:

```bash
git add .
git commit -m "ci: update sandbox deployment branch"
git push
```

This triggers GitHub Actions deployment workflow.

### Deployment Result

* Application builds successfully
* Deployment pipeline runs
* Changes become available in sandbox environment

---

# 3. Sandbox / UAT Testing Phase

After deployment:

* Perform developer testing
* Share environment URL with QA/UAT team
* QA validates feature
* Resolve bugs/issues if found

---

# 4. Release / UAT Deployment Workflow

## Release Branch Naming Convention

Typical format:

```text
release/DD-MM-YYYY
```

Example:

```text
release/26-05-2026
```

---

## Step 1 — Update Release/UAT YAML

Inside `.github` deployment workflow:

Example:

```text
gke-uat.yml
```

Update branch:

```yaml
branch: release/26-05-2026
```

Commit and push:

```bash
git add .
git commit -m "ci: update release deployment branch"
git push
```

---

# 5. Create Pull Request to Release Branch

Create PR:

```text
feature/my-feature
→
release/26-05-2026
```

Before merge ensure:

* GitHub Actions validations pass
* Commit message validation passes
* Automated review comments resolved
* Reviewer approval obtained

Then merge PR.

---

# 6. Release Environment Testing

After merge:

* Release branch deploys automatically
* QA/UAT performs release validation again

If release testing passes:

* proceed to production deployment

---

# 7. Production Deployment Workflow

Create PR:

```text
feature/my-feature
→
prod
```

Again ensure:

* validations pass
* review comments resolved
* reviewer approval obtained

Then merge.

---

# 8. Production Deployment

After merge into `prod`:

* Production deployment workflow runs
* Feature becomes live in production

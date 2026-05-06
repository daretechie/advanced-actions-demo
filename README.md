# advanced-actions-demo

> Advanced GitHub Actions patterns: OIDC-based AWS authentication (no long-lived credentials),
> build matrix across Node 18+20, reusable `workflow_call` pattern, and environment-targeted
> manual deployment to EC2.

**Context:** This is the pipeline implementation from [devops-labs Module-3 Mini-Project 11](https://github.com/darestack/devops-labs/tree/main/Module-3/mini-project-11). Full implementation notes and evidence live there.

---

## What This Demonstrates

| Pattern | Implementation | Why It Matters |
|---|---|---|
| **OIDC AWS auth** | GitHub assumes an IAM role via `aws-actions/configure-aws-credentials` | No `AWS_ACCESS_KEY_ID` stored in secrets — credentials are short-lived tokens |
| **Build matrix** | `strategy.matrix` across Node 18 and 20 | Parallel test runs, catches version-specific breakage before merge |
| **Reusable workflows** | `workflow_call` trigger in `reusable-lint-test.yml` | Shared lint/test logic — one change propagates to all consuming workflows |
| **Environment targeting** | `workflow_dispatch` with `environment` input (preview / staging / prod) | Manual deploy with environment-gated protection rules |
| **Least-privilege IAM** | IAM role trust policy scoped to this exact repo + ref | Principle of least privilege — compromise of one repo doesn't affect others |

---

## Workflow Structure

```
.github/workflows/
├── build.yml               # Matrix build: Node 18 + 20, npm cache, calls reusable-lint-test
├── reusable-lint-test.yml  # workflow_call: shared lint + test logic
└── deploy.yml              # workflow_dispatch: OIDC role assumption + EC2 deploy
```

### OIDC Setup (deploy.yml)

```yaml
permissions:
  id-token: write   # Required for OIDC token request
  contents: read

- uses: aws-actions/configure-aws-credentials@v4
  with:
    role-to-assume: arn:aws:iam::ACCOUNT_ID:role/github-actions-deploy
    aws-region: us-east-1
```

**IAM trust policy condition:** Restricts to `repo:darestack/advanced-actions-demo:ref:refs/heads/main` — the role cannot be assumed from any other repo or branch.

### Reusable Workflow Pattern

```yaml
# In build.yml
jobs:
  lint-test:
    uses: ./.github/workflows/reusable-lint-test.yml
    with:
      node-version: ${{ matrix.node }}
```

---

## Environment Targeting

Manual dispatch selects target environment:

```
workflow_dispatch inputs:
  environment: preview | staging | prod
```

GitHub Environments can be configured with:
- Required reviewers before production deploys
- Environment-specific secrets
- Deployment protection rules

---

## How to Use

```bash
git clone https://github.com/darestack/advanced-actions-demo.git
cd advanced-actions-demo
npm ci
npm test
npm run lint
```

Push to `main` to trigger matrix build. Use **Actions → Deploy → Run workflow** to trigger a manual deployment, selecting your target environment.

---

## Stack

`GitHub Actions` · `AWS` · `OIDC` · `IAM` · `Node.js` · `EC2`

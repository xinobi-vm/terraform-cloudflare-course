# Section 00 — Lab foundations

**Time:** 30–45 minutes  
**Approach:** Guided apprenticeship; you run the account, Git and GitHub steps.

## Outcome

By the end of this lab, you will have:

- Separate course and Terraform lab GitHub repositories
- A course `main` branch containing only `README.md`
- This guide committed only on `section/00-lab-foundations`
- A non-production Cloudflare zone and disposable DNS name selected
- A least-privilege Cloudflare API token loaded locally without committing it
- A verified set of local tools

No Cloudflare infrastructure is created or changed in this section.

## Concepts

- **Course repository:** durable learning material; no deployment pipeline.
- **Lab repository:** real Terraform configuration and, later, CI/CD.
- **API token:** a revocable credential with explicitly limited permissions and resources.
- **Sensitive local file:** `.env` stores local values only and must remain ignored by Git.

## Prerequisites

- macOS or Linux with a shell
- Git, Terraform and GitHub CLI (`gh`)
- A GitHub account
- A Cloudflare account with an active non-production zone

The initial machine check found Git, Terraform, `gh`, `jq` and VS Code available. Terraform is currently v1.5.7 and `gh` is not yet authenticated. We will deliberately pin and align Terraform versions before CI/CD rather than silently upgrading tools during this first lab.

## Safety boundary

Use an existing zone only if changes to a disposable record cannot affect production. The lab record will be `terraform-lab.<your-zone>` unless that name is already in use. We will inspect the zone and plan before creating anything in Section 01.

## 1. Verify local tools

Run:

```bash
terraform version
git --version
gh --version
jq --version
```

**Expected evidence:** every command reports a version. Do not copy API tokens or account secrets into the terminal output you share.

### Git commit identity

If a commit later says that your identity is unknown, configure it **locally in that repository**, not globally:

```bash
git config user.name "Your Name"
git config user.email "Your GitHub email"
```

## 2. Authenticate GitHub CLI

This is an interactive step that you own:

```bash
gh auth login
```

Choose GitHub.com, your preferred Git protocol, and authentication through the browser. Allow Git to use your GitHub credentials when offered.

Verify authentication:

```bash
gh auth status
```

## 3. Publish the course repository

Enter the course directory containing this guide and its companion `README.md`:

```bash
cd terraform-cloudflare-course
```

The exact path depends on where you opened the shell. If these directories are nested in your workspace, use that full path.

Initialize the repository and commit **only the README** on `main`:

```bash
git init -b main
git add README.md
git commit -m "Add course navigation"
```

Do not run `git add .` here: `SETUP.md` must not be committed to `main`.

Create the private GitHub repository and publish `main`:

```bash
gh repo create terraform-cloudflare-course --private --source=. --remote=origin --push
```

If that repository name is unavailable, choose a unique name and use it consistently instead.

Create and publish the standalone section branch:

```bash
git switch -c section/00-lab-foundations
git add SETUP.md
git commit -m "Add section 00 lab guide"
git push -u origin section/00-lab-foundations
```

**Predict first:** which files should `main` contain now, and which files should this branch contain?

Verify:

```bash
git ls-tree --name-only main
git ls-tree --name-only HEAD
```

**Expected evidence:** `main` lists only `README.md`; the section branch lists `README.md` and `SETUP.md`.

## 4. Publish the separate Terraform lab repository

In a new shell location, enter the prepared lab directory:

```bash
cd terraform-cloudflare-lab
```

Initialize and publish it:

```bash
git init -b main
git add README.md .gitignore .env.example
git commit -m "Initialize Terraform lab"
gh repo create terraform-cloudflare-lab --private --source=. --remote=origin --push
```

Keep this repository private. Future sections will add infrastructure through pull requests rather than pushing directly to a protected `main`.

## 5. Prepare Cloudflare access

In the Cloudflare dashboard:

1. Select your non-production zone.
2. Confirm that `terraform-lab.<your-zone>` is not already in use; choose another unique record name if needed.
3. Copy the zone ID from the zone overview.
4. Open **My Profile → API Tokens → Create Token**.
5. Create a custom token with only:
   - **Zone → DNS → Edit**
   - **Zone → Zone → Read**
6. Under **Zone Resources**, select **Include → Specific zone → your lab zone**.
7. Create the token and store it temporarily in your password manager or directly in the ignored `.env` file in the next step.

Do not use the Cloudflare Global API Key. Do not grant account-wide or all-zone access for this lab.

## 6. Load local secrets safely

From the Terraform lab directory:

```bash
cp .env.example .env
code .env
```

Fill in the values without quotes or extra spaces:

```dotenv
CLOUDFLARE_API_TOKEN=paste_your_token_here
CLOUDFLARE_ZONE_ID=paste_your_zone_id_here
LAB_RECORD_NAME=terraform-lab
```

Verify that Git will ignore the real file:

```bash
git check-ignore -v .env
git status --short
```

**Expected evidence:** `.env` is reported by `git check-ignore` and does not appear as an untracked file in `git status`.

Load the values into the current shell:

```bash
set -a
source .env
set +a
```

Check their presence **without printing their values**:

```bash
[ -n "${CLOUDFLARE_API_TOKEN:-}" ] && echo "Cloudflare token loaded" || echo "Cloudflare token missing"
[ -n "${CLOUDFLARE_ZONE_ID:-}" ] && echo "Cloudflare zone ID loaded" || echo "Cloudflare zone ID missing"
```

Optionally verify the token itself with a read-only Cloudflare API request:

```bash
curl -sS \
  -H "Authorization: Bearer ${CLOUDFLARE_API_TOKEN}" \
  https://api.cloudflare.com/client/v4/user/tokens/verify \
  | jq '{success, status: .result.status}'
```

**Expected evidence:** `"success": true` and `"status": "active"`. This validates the token, not every zone permission; Terraform planning in Section 01 will test those permissions.

## Break-and-fix exercise: test the state-file guardrail

Terraform state can contain sensitive values and must not be committed. Simulate an accidental state file:

```bash
printf '{}\n' > terraform.tfstate
git add terraform.tfstate
```

**Expected evidence:** Git refuses with an “ignored by one of your .gitignore files” message. Do not force-add it.

Clean up only this empty simulated file:

```bash
rm terraform.tfstate
```

Inspect `.gitignore` and explain why `.env.example` is committed while `.env` is ignored.

## Checkpoint

Confirm all of these without exposing secret values:

- [ ] `gh auth status` succeeds
- [ ] Both GitHub repositories exist separately
- [ ] Course `main` contains only `README.md`
- [ ] `SETUP.md` exists only on the section branch
- [ ] The Terraform lab repository ignores `.env`, `.terraform/`, state and plan files
- [ ] A non-production Cloudflare zone and unique lab record name are selected
- [ ] The API token is scoped to DNS Edit and Zone Read for that one zone
- [ ] The token is active and loaded in the local shell
- [ ] No infrastructure change has been made

Be able to explain:

1. Why can the course repository safely have no Terraform CI/CD pipeline?
2. Why is the Cloudflare Global API Key the wrong credential for this lab?
3. Why do we commit `.env.example` but ignore `.env` and `terraform.tfstate`?

## Troubleshooting

- **`gh auth status` fails:** rerun `gh auth login`; do not place a token in Terraform files.
- **A repository name already exists:** choose a unique name rather than overwriting or deleting the existing repository.
- **Git identity error:** use the repository-local `git config` commands in Step 1.
- **Cloudflare token verification fails:** recreate or roll the token; never paste it into an issue or commit.
- **`.env` appears in `git status`:** stop and fix `.gitignore` before any commit.
- **Token is loaded in a previous shell but not a new one:** rerun the `set -a; source .env; set +a` sequence from the lab directory.

## Recap and next step

You now have a safe boundary between learning material and infrastructure, plus credentials limited to one Cloudflare zone. Section 01 will introduce the Terraform workflow by planning, creating, changing and destroying only the selected disposable DNS record with local state.

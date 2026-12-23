# Terraform with Cloudflare

A guided, hands-on course that progresses from Terraform fundamentals to an enterprise-style Cloudflare deployment workflow.

## Before you begin

You need two separate repositories:

- **Course repository:** contains only navigation and section guides. It never deploys infrastructure.
- **Terraform lab repository:** contains the Terraform configuration, state references and GitHub Actions deployment workflows.

Use a non-production Cloudflare account and zone. Do not use production DNS records as disposable lab resources.

## How the course works

1. Sections are completed in order.
2. Each section lives on its own branch in this course repository.
3. The instructions for a section are in that branch's root `SETUP.md` file.
4. Perform the hands-on work in the separate Terraform lab repository.
5. Complete the validation and checkpoint before starting the next section.
6. Section branches are permanent, standalone guides. **Do not merge, rebase or cherry-pick them into `main`.**
7. Every new section branch starts directly from `main`; it does not include guides from other section branches.

The `main` branch intentionally contains only this README.

## Start a section

Check that the section branch exists, then switch to it:

```bash
git fetch origin
git switch section/00-lab-foundations
```

Open the guide:

```text
SETUP.md
```

For a locally cloned repository without the remote branches, use:

```bash
git switch --track origin/section/00-lab-foundations
```

## Section order

| Section | Course branch | Result |
|---|---|---|
| 00 | `section/00-lab-foundations` | Safe local and GitHub lab setup |
| 01 | `section/01-terraform-essentials` | Terraform-managed disposable DNS record |
| 02 | `section/02-state-and-github` | Remote state and automation-ready configuration |
| 03 | `section/03-early-ci-cd` | PR plan and protected-approval apply pipeline |
| 04 | `section/04-reusable-configuration` | Reusable, validated configuration inputs |
| 05 | `section/05-state-operations-drift` | Importing, drift detection and recovery |
| 06 | `section/06-modules-cloudflare` | Reusable modules and broader Cloudflare resources |
| 07 | `section/07-multiple-environments` | Isolated development and production environments |
| 08 | `section/08-quality-security-testing` | Testing, security and hardened delivery |
| 09 | `section/09-enterprise-architecture` | Enterprise ownership and governance patterns |
| 10 | `section/10-capstone` | End-to-end operations and troubleshooting |

Only start a section after its guide has been prepared on the corresponding branch.

## Move to the next prepared section

Save your work, switch to `main`, and then switch to the next existing section branch:

```bash
git switch main
git switch section/01-terraform-essentials
```

If the branch does not exist yet, prepare it before continuing. Do not create a section by branching from the previous section.

## Lab rules

- Read every Terraform plan before applying it.
- Start with the smallest Cloudflare scope that demonstrates the concept.
- Never commit API tokens, `.env` files, Terraform state or plan files.
- Do not expose deployment credentials to untrusted pull requests.
- Keep infrastructure changes in the lab repository, not this course repository.

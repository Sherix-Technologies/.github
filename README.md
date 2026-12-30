# Sherix Technologies · GitHub defaults

Shared starting points for proposing, reviewing and verifying a change across Sherix projects. Use the instructions in the project you are working on first.

| I want to… | Use |
| --- | --- |
| Report a problem | [Problem report](.github/ISSUE_TEMPLATE/01-problem.yml) |
| Suggest a new outcome or improvement | [Change proposal](.github/ISSUE_TEMPLATE/02-change.yml) |
| Submit work for review | [Pull request template](.github/pull_request_template.md) |
| Understand the review process | [Contribution guide](CONTRIBUTING.md) |

Open the issue or pull request in the affected project. Use this repository for changes to the shared defaults themselves.

## For maintainers

GitHub uses these defaults when this repository is public and the receiving repository lacks the corresponding local file. A valid local issue form, template or issue configuration replaces the entire shared issue selection. Other file types are resolved independently. There is no need to copy inherited files into every project.

To check a change, visit **Issues → New issue** in a project without local issue templates. Preview each form without submitting it. Open a new pull request comparison in a project without a local PR template and check the prefilled description. Confirm a project with custom forms still presents its own choices.

Keep examples fictional and broadly applicable. Shared templates do not enable automated checks, change permissions or enforce merge rules.

[GitHub documentation on default community health files](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file)

## Reusable GitHub Actions workflows

These workflows are opt-in. Each project decides when to call them. They run against the calling project with read-only repository access and no deployment credentials. Review a release commit and replace `REVIEWED_SHA` below with its full 40-character SHA. Keep the pin until you have tested a newer revision.

| Workflow | Required setup | What runs |
| --- | --- | --- |
| [npm-ci.yml](.github/workflows/npm-ci.yml) | Choose `node-version`. Commit a lockfile. | Clean install, lint, tests and build. Disable an individual step with `lint: false`, `test: false` or `build: false` only when it does not apply. At least one must run. |
| [django-ci.yml](.github/workflows/django-ci.yml) | Choose `python-version`. Provide `requirements.txt` and `manage.py` with isolated test defaults. | Install, system check, migration drift check and noninteractive tests. Optionally provide one `test-label`. |
| [static-delivery.yml](.github/workflows/static-delivery.yml) | Commit a dedicated publish directory, default `dist`. | Check the entry point, its local scripts, images and styles, and JavaScript syntax. Reject hidden files and symlinks. Upload a three-day artifact. |

The optional `directory` input selects a project subfolder for npm or Django, or the actual output folder for static delivery. Use trusted, fixed paths. Never pass secrets, production data or the repository root as static content.

### Example caller

```yaml
name: Check change
on:
  pull_request:
  push:
    branches: [main]
permissions:
  contents: read
jobs:
  verify:
    uses: Sherix-Technologies/.github/.github/workflows/npm-ci.yml@REVIEWED_SHA
    with:
      node-version: '22'
```

### Delivery boundary

For a checked-in site, call the static workflow as a job named `package`. In the caller, set `needs: package` on the deployment job and download the current run’s artifact with `name: ${{ needs.package.outputs.artifact }}`. Only allow production deployment on an approved branch push. Keep provider credentials scoped to the project’s deployment step. Do not use a pull request artifact to deploy production.

For build-based projects, let the caller choose the hosting provider. Require the validation job before publishing and retain any separate test reporting, approvals and cleanup jobs. Do not give untrusted pull requests production credentials.

### Maintenance

Run `actionlint .github/workflows/*.yml` on edits. Check callers on a review branch before updating production pins. If a version regresses, restore the last reviewed SHA in each affected caller. A workflow in this repository never changes another repository automatically.

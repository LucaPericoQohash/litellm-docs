---
title: Add a skill from GitHub
sidebar_label: Add from GitHub
description: Import a skill from GitHub in the LiteLLM dashboard or with curl. Use GitHub Actions to sync changes after each merge.
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Add a skill from GitHub

<span id="sync-skills-from-github" />

<SinceVersion v="1.110.0" />

Add [view-usage](https://github.com/BerriAI/litellm-skills/tree/main/view-usage) to [Skills Hub](../skills_gateway.md). Once your team installs it, they can ask their agent, “Which team spent the most on AI last week?”

{/* TODO: Add a Loom walkthrough of the GitHub environment and Skills Hub review steps. */}

## Before you begin

You need write access to Skills Hub. The dashboard and API copy a public skill once. For automatic updates or private repositories, [use GitHub Actions](#set-up-github-actions).

## Import a skill

<Tabs queryString="method">
<TabItem value="dashboard" label="Dashboard" default>

1. In **Skills Hub**, select **+ Register your skill** > **Add from URL**. Older dashboards call this **Import URL**.
2. Paste `https://github.com/BerriAI/litellm-skills` into **Source URL**.
3. Select **Store a copy in LiteLLM** and enter `view-usage` in **Skill selector**.
4. Select **Submit for approval**. If you're a proxy admin, select **Register skill** to publish immediately.

![The registration form with the LiteLLM skills repository and view-usage selected.](../../img/skills_gateway/github-import.png)

Track the request in **My submissions**. After [approval](#approve-a-skill), open **Published skills** > **view-usage** > **Install / Share**.

</TabItem>
<TabItem value="api" label="API">

In Bash, replace `https://litellm.example.com` with your gateway URL. Enter your [virtual key](../proxy/virtual_keys.md) at the prompt.

```bash
LITELLM_URL="https://litellm.example.com"
read -rsp "LiteLLM key: " LITELLM_API_KEY
echo

curl --fail-with-body "$LITELLM_URL/skill-hub/skills/import" \
  -H "Authorization: Bearer $LITELLM_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url":"https://github.com/BerriAI/litellm-skills","skill":"view-usage"}'
```

For a different skill, replace `url` with your repository URL and `skill` with the name in `SKILL.md`.

If you see `pending_review`, send the `submission_id` to a [proxy admin](./api.md#submissions-and-approval). Admin keys publish immediately.

<details>
<summary>Verify the published version</summary>

```bash
curl --fail-with-body "$LITELLM_URL/skill-hub/skills/view-usage" \
  -H "Authorization: Bearer $LITELLM_API_KEY"
```

Expect `"name": "view-usage"` and `"version": "1.0.0"`. If the import returns `409`, [update the existing skill](./api.md#versions-and-updates).

</details>

</TabItem>
</Tabs>

<details id="approve-a-skill">
<summary>Approve a skill as a proxy admin</summary>

Open **Skills Hub** > **Submissions**. Select **Review** beside `view-usage`.

![The pending view-usage submission and its Review button.](../../img/skills_gateway/github-submissions.png)

Select **Download submitted ZIP** and inspect the files. Choose **Approve and publish** or **Reject**. New skills are [public by default](./access.md).

</details>

## Set up GitHub Actions

GitHub checks pull requests and submits changed skills for approval after each merge to `main`. New skills are [public by default](./access.md), even if the repository is private.

<span id="add-the-workflow" />
<span id="require-review-before-each-merge" />

<details id="configure-the-upload-job">
<summary>Set up the workflow as a repository admin</summary>

Use a GitHub runner that can reach your gateway over HTTPS. Private repositories need a plan that supports environments and rulesets, such as GitHub Pro or Team.

1. Open **Settings** > **Environments** > **New environment**. Name it `skills`.
2. Under **Deployment branches and tags**, choose **Selected branches and tags**. Add a branch rule for `main`.
3. Add `LITELLM_URL` as an **environment variable**. Use the gateway base URL without `/v1` or `/skill-hub`.
4. Add `LITELLM_API_KEY` as an **environment secret**. Use a dedicated member key with write access.

![The skills environment restricts deployments to main and stores the URL and key separately.](../../img/skills_gateway/github-environment.svg)

Save the [sync script](pathname:///examples/skills-gateway/sync_skills.py) as `ci/sync_skills.py`. Save this workflow as `.github/workflows/skills.yml`.

```yaml title=".github/workflows/skills.yml"
name: LiteLLM skills
on:
  pull_request:
    branches: [main]
  push:
    branches: [main]
  workflow_dispatch:
  # To check hourly as well, uncomment the next two lines.
  # schedule:
  #   - cron: '17 * * * *'

permissions:
  contents: read

jobs:
  review:
    name: skills-review
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@de0fac2e4500dabe0009e67214ff5f5447ce83dd # v6.0.2
        with:
          persist-credentials: false
      - run: python3 -I ci/sync_skills.py check
      - name: Scan all skills for secrets
        run: |
          if [ ! -d skills ]; then exit 0; fi
          docker run --rm --network none -v "$PWD/skills:/skills:ro" \
            ghcr.io/gitleaks/gitleaks@sha256:c00b6bd0aeb3071cbcb79009cb16a60dd9e0a7c60e2be9ab65d25e6bc8abbb7f \
            dir /skills --redact --ignore-gitleaks-allow --exit-code 1
      # Add your security scanner here. Fail the job if a check fails.

  sync:
    needs: review
    if: github.ref == 'refs/heads/main' && github.event_name != 'pull_request'
    environment: skills
    concurrency: litellm-skills
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@de0fac2e4500dabe0009e67214ff5f5447ce83dd # v6.0.2
        with:
          persist-credentials: false
      - name: Stop if main has moved
        env:
          GH_TOKEN: ${{ github.token }}
        run: |
          tip=$(gh api "repos/$GITHUB_REPOSITORY/commits/main" --jq .sha)
          test "$tip" = "$GITHUB_SHA" || { echo "Run the newest main commit."; exit 1; }
      - name: Sync reviewed skills
        env:
          LITELLM_URL: ${{ vars.LITELLM_URL }}
          LITELLM_API_KEY: ${{ secrets.LITELLM_API_KEY }}
        run: python3 -I ci/sync_skills.py apply
```

Open a pull request with both files and a [skill folder](#prepare-the-repository). Under **Checks**, confirm that `skills-review` passes and GitHub skips `sync`.

In **Settings** > **Rules** > **Rulesets**, require pull requests, one approval and `skills-review` on `main`. Dismiss stale approvals when files change. Review the workflow and skill files before merging.

</details>

<details id="prepare-the-repository">
<summary>Add a skill folder to your repository</summary>

In your own repository, save this example as `skills/weekly-usage/SKILL.md`. The sync script requires a four-line header. Match the skill name to its folder and keep the description on one line.

```markdown
---
name: weekly-usage
description: Summarize a weekly usage report by team.
---
Rank teams by spend and highlight the largest change from last week.
```

Commit the folder with any scripts and references. From the repository root, run the check with Python {{python_min_version}} or later.

```bash
python3 -I ci/sync_skills.py check
```

Expect `CHECKED 1 skill(s)` for one committed skill. Open a pull request against `main`.

A matching name updates an existing skill. Renaming a skill creates a new entry. Deleting a folder keeps the published skill available until an admin [unpublishes it](./access.md#make-a-skill-private).

</details>

<details id="verify-the-sync">
<summary>Check the sync after a merge</summary>

Open **Actions** > **LiteLLM skills**. Select the latest run on `main` and open **sync** > **Sync reviewed skills**.

| Log entry | Next step |
| --- | --- |
| `SUBMITTED` | Send the submission ID to a [proxy admin](#approve-a-skill). |
| `PENDING` | Review the open submission. If it's outdated, reject it and rerun the job. |
| `UNCHANGED` | The published files match the commit. |
| `PUBLISHED` | Check the new version in Skills Hub. |
| `CHECKED 0 skill(s)` | Commit the skill folder under `skills/`. |
| `HTTP 409` | Compare the published version with the commit before retrying. |

Each comparison downloads the published ZIP and counts toward [download totals](./api.md#download-counts-and-history).

</details>

<details id="preview-changes-or-retry-on-a-schedule">
<summary>Preview changes, schedule retries or publish directly</summary>

To preview changes, replace `apply` with `plan` in the workflow. Look for `WOULD CREATE` or `WOULD UPDATE`. Restore `apply` to resume uploads.

To retry hourly, uncomment both `schedule` lines. Set `main` as the default branch.

To publish directly, use a proxy admin key and run `python3 -I ci/sync_skills.py apply --admin-publish`. The flag skips the pending submission check. The admin key lets the workflow publish without review.

</details>

## What's next?

- [Choose who can install a skill](./access.md).
- [Publish a new version](./dashboard.md#publish-a-new-version).

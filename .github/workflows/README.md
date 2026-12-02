<!-- SPDX-License-Identifier: CC-BY-4.0 -->

# Documentation website workflow

[`docs-website.yml`](docs-website.yml) builds the site and publishes it on GitHub
Pages, from the `gh-pages` branch of the repository:

| URL | Content | Published |
|---|---|---|
| `https://sgarg00.github.io/openairinterface5g/` | Official documentation | On every push to `develop` |
| `https://sgarg00.github.io/openairinterface5g/pr-<N>/` | Preview of pull request `<N>` | On every push to a pull request with a CI label |

A preview is removed when its pull request is closed or merged.

## When it runs

| Event | Started by | Condition |
|---|---|---|
| Push to `develop` | `jenkins-dispatch.yml`, job `docs-website` | Always |
| Pull request opened, pushed or reopened | `jenkins-dispatch.yml`, job `docs-website` | The PR has a CI label (`check-labels`) |
| Label `retrigger-ci` added to a pull request | `jenkins-dispatch.yml`, job `docs-website` | The PR has a CI label (`check-labels`) |
| Pull request closed or merged | `docs-website.yml` itself (`pull_request_target: closed`) | Always |

`docs-website` runs after `detect-changes`, so it is started by the same events
as the Jenkins trigger: adding any other label does not start a build.

If the change touches `doc/website/` or `zensical.toml`, which run code during
the build, `docs-website` also waits for `require-maintainer-approval`
(environment `ci-approval`), like `trigger-jenkins`.

## Jobs

1. **`build-site`** (skipped when a pull request is closed)
   - Checks out the pull request head, or the pushed `develop` commit, with a
     read-only token and without keeping credentials.
   - Runs [`doc/website/run.py`](../../doc/website/README.md) `build --strict` with the pinned dependencies: any
     warning (broken link or anchor) fails the job, and nothing is published.
   - Uploads `build/website/` as the artifact `docs-site`, kept for seven days
     (download it from the workflow run).
2. **`publish-site`** (after a successful build, or directly when a pull request is closed or its build fails)
   - Downloads the artifact, clones `gh-pages` and updates it:

     | Event | Change on `gh-pages` | Commit and push |
     |---|---|---|
     | Push to `develop` | Everything except `pr-*/` and `.nojekyll` is replaced | New commit, normal push |
     | Pull request pushed | `pr-<N>/` is replaced | Amends the top commit if it is a preview commit (`--force-with-lease`), otherwise a new commit |
     | Pull request closed, or its build failed | `pr-<N>/` is deleted | Same as above |

     `develop` commits are never amended or force-pushed. Previews only amend
     the preview commit above the latest `develop` commit, so they do not grow
     the repository. If `gh-pages` changed since the clone, the push is rejected
     and retried (3 attempts), so no update is lost.
   - Sets the commit status `docs-website / preview-site` on the pull request,
     shown with the same prefix as the jobs (`Duranta Jenkins Dispatch / ...
     (pull_request_target)`): its **Details** opens the preview. The link is
     also in the run summary.

GitHub then runs its own `pages-build-deployment` workflow, which puts the new
`gh-pages` content online in about a minute.

## Reporting

On a pull request, the workflow adds three checks next to the merge button:

| Check | Meaning |
|---|---|
| `docs-website / build-site` | The strict build. Red on any warning or error: see the job log |
| `docs-website / publish-site` | Update of `gh-pages`. Skipped if the build failed |
| `docs-website / preview-site` | Only after a successful publication: **Details** opens the preview |

`docs-website / preview-site` is a commit status, not a job: it is listed in the
checks above the merge button, but not in the **Checks** tab. It is a status
because GitHub replaces the **Details** link of check runs created by a
workflow with the page of the check run.

Each push gets new checks on its head commit. On `develop`, the two jobs appear
in the checks of the pushed commit and in the Actions tab, without
`docs-website / preview-site`.

## Security

Building a pull request runs its code (`doc/website/run.py`, the packages of
`doc/website/requirements.txt`, the extensions of `zensical.toml`, and any HTML
in its Markdown pages), and its preview is published under the same address as
the official documentation. Changes to `doc/website/` or `zensical.toml` are
only built after a maintainer approves `ci-approval`, on every push. Markdown
pages are built without approval: before adding a CI label, check the diff for
raw HTML or `<script>`.

The checkout of pull request code from `pull_request_target` needs
`allow-unsafe-pr-checkout: true`. The risk is limited because:

- the build only runs after a maintainer has added a CI label;
- `build-site`, which runs the pull request code, has a read-only token and keeps no credentials;
- `publish-site`, which can write, never runs pull request code, and only replaces
  `pr-<N>/`: a pull request cannot change the official site.

## One-time setup

In `sgarg00/openairinterface5g`, a repository administrator:

1. Creates the `gh-pages` branch, with a commit named `Docs previews`:

   ```bash
   git switch --orphan gh-pages
   touch .nojekyll
   git add .nojekyll
   git commit -s -S -m "Docs previews"
   git push origin gh-pages
   git switch -
   ```

   Add only `.nojekyll`: on the orphan branch, untracked files of the working
   tree (`build/`, `.venv/`, ...) are still there.

2. In **Settings > Pages**, selects **Deploy from a branch**, `gh-pages`, `/ (root)`.
3. If `gh-pages` gets a branch protection rule, allows force pushes by GitHub Actions.

## Testing on sgarg00/openairinterface5g

For the moment, `mkdocs-docs-zensical` is the default branch of
`sgarg00/openairinterface5g` and stands in for `develop`: it contains the
documentation website (`doc/website/`) and the workflow.

### 1. Configure the repository

In the GitHub web interface of `sgarg00/openairinterface5g`:

1. **Settings > General > Default branch**: `mkdocs-docs-zensical`. GitHub runs
   `pull_request_target` workflows from the default branch.
2. **Settings > Actions > General**: allow actions.
3. **Settings > Secrets and variables > Actions > Variables**: create the label
   variables read by `check-labels`: `BUILD_ONLY_LABEL`, `DOC_LABEL`,
   `NR_LABEL`, `NRUE_LABEL`, `LTE_LABEL`, `CI_LABEL`, `ORU_LABEL` and
   `RETRIGGER_CI_LABEL`, e.g. `DOC_LABEL` = `documentation`. Give each one a
   value: with an empty variable, `check-labels` also passes for pull requests
   without any label.
4. **Settings > Environments**: create `ci-approval` with yourself as
   **Required reviewer**, otherwise the approval passes at once.
5. **Issues > Labels**: create the label used for the test, e.g. `documentation`.
6. [One-time setup](#one-time-setup): `gh-pages` and Pages.

`trigger-jenkins` fails on this repository, which has no Jenkins secrets. This
is expected and does not affect `docs-website`.

### 2. Run the workflow on mkdocs-docs-zensical

The workflows only run for pushes to `develop` and pull requests to `develop`.
Add a test-only commit that replaces `develop` by `mkdocs-docs-zensical` in
their triggers, and push it:

```yaml
# .github/workflows/jenkins-dispatch.yml
on:
  pull_request_target:
    types: [opened, synchronize, reopened, labeled]
    branches: [mkdocs-docs-zensical]
  push:
    branches:
      - mkdocs-docs-zensical

# .github/workflows/docs-website.yml
  pull_request_target:
    types: [closed]
    branches: [mkdocs-docs-zensical]
```

```bash
git switch mkdocs-docs-zensical
# edit both files as above
git commit -s -S -am "TEST ONLY: run the workflows on mkdocs-docs-zensical"
git push origin mkdocs-docs-zensical
```

This push publishes the official site (test 1 below).

### 3. Test cases

The jobs of `docs-website` run inside the **Duranta Jenkins Dispatch** run.
Closing a pull request starts a separate **Docs Website** run.

Commits of test pull requests must be signed and signed off
(`git commit -s -S`), or `verify-signed-commits` and `verify-commit-emails`
fail and nothing is built.

| # | Test | How | Expected |
|---|---|---|---|
| 1 | Official site | The push of [step 2](#2-run-the-workflow-on-mkdocs-docs-zensical) | `docs-website / build-site` and `docs-website / publish-site` green; site at `https://sgarg00.github.io/openairinterface5g/` after about a minute; artifact `docs-site` in the run |
| 2 | No label | `git switch -c test-pr origin/mkdocs-docs-zensical`, change a `.md` file, commit, `git push origin test-pr`, then `gh pr create -R sgarg00/openairinterface5g -B mkdocs-docs-zensical -H test-pr -f` | `check-labels` red, `docs-website` skipped, no preview |
| 3 | Label only | `gh pr edit <N> -R sgarg00/openairinterface5g --add-label documentation` | `check-labels` green, `docs-website` skipped: adding a label does not start a build, as for Jenkins |
| 3b | Preview | `gh pr edit <N> -R sgarg00/openairinterface5g --add-label retrigger-ci` (or push to the pull request) | One build; three checks; `docs-website / preview-site` **> Details** opens `https://sgarg00.github.io/openairinterface5g/pr-<N>/`; `retrigger-ci` removed by the `cleanup` job |
| 4 | Update | Commit and push again to `test-pr` | Preview updated; `git fetch origin gh-pages && git log --oneline origin/gh-pages` shows one `Docs previews` commit on top |
| 5 | Strict build | Add a broken link, e.g. `[x](missing.md)`, and push | `build-site` red with the warning in its log; `publish-site` removes `pr-<N>/`; no `preview-site` status |
| 6 | Official site and preview | Push a change to `mkdocs-docs-zensical` while the preview exists | Site updated, `pr-<N>/` kept, a new `Docs: develop` commit in `gh-pages` |
| 7 | Close | Close the pull request | `pr-<N>/` removed |

### 4. Clean up

- Remove the `TEST ONLY` commit from `mkdocs-docs-zensical` before using the
  branch for a pull request.
- Delete the test branch and, if no longer needed, `gh-pages`:

  ```bash
  git push origin --delete test-pr gh-pages
  ```

- In the web interface: set the default branch back to `develop`, and delete the
  label variables and the test label, and disable Pages, if they are no longer
  needed.

## Known behaviour

- A pull request that fails the strict build has no preview until a build
  succeeds; the last good build stays downloadable as the `docs-site` artifact
  of its run for seven days.
- The `docs-website / preview-site` check stays on old commits after the preview is removed.

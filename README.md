# Reusable Drupal Workflows
This repository hosts reusable workflows for Github Actions for use with Drupal modules. The workflows can be found in `.github/workflows`.

The rest of the repository is dedicated to a custom Drupal module (`passing_tests`) that the `Self-test` workflow (`testing.yml`) runs through `islandora-module-ci.yml` on every push and pull request to `main`.

## Usage
Please refer to [Github's official documentation for reusable workflows](https://docs.github.com/en/actions/using-workflows/reusing-workflows).

```yaml
name: CI

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]
  workflow_dispatch:

permissions:
  contents: read

jobs:
  islandora-module-ci:
    uses: digitalutsc/reusable_workflows/.github/workflows/islandora-module-ci.yml@main
    with:
      module_name: my_module
```

Set `branches` to the branch you release from. `@main` follows every change to this repository; pin a tag or commit SHA to control when a module picks up changes.

## Workflows
### islandora-module-ci.yml
Runs the module in the `ghcr.io/islandora/ci` image (the same image Islandora's own modules use): the module is mounted read-only at `web/modules/contrib/<module_name>`, enabled, and its tests are run. One job per Drupal × PHP combination.

#### Which versions it tests
The matrix is computed on every run, so a new Drupal or PHP release needs no change here or in the modules:

* **Drupal majors:** every major that drupal.org lists as supported (`supported_branches` in `https://updates.drupal.org/release-history/drupal/current`). A major drops out when drupal.org stops supporting it.
* **Drupal minors:** up to `minors_per_major` of the newest minors of each of those majors that have a stable release **and** are still listed as supported. A minor drupal.org no longer supports isn't tested (today Drupal 10 is 10.6 only, since 10.5 is out of support), and a supported minor still in beta or RC isn't tested until its first stable release.
* **Next major:** a supported major with no stable release yet gets its newest branch (e.g. `12.0` while Drupal 12 is in beta). Its jobs are **non-blocking**: a failure shows as a warning, not a red check. It becomes blocking by itself once its first stable release is out. Turn it off with `include_next_major: false`.
* **PHP:** every version that `ghcr.io/islandora/ci` is built for, between the minor's minimum (`core/composer.json`) and the newest PHP that Drupal core's own CI tests on that branch (its `.gitlab-ci.yml`). `composer.json` has no upper bound, and e.g. Drupal 10 fails on PHP 8.5. Today: 10.6 on 8.3 and 8.4, 11.3 and 11.4 on 8.3, 8.4 and 8.5, 12.0 on 8.5 (9 jobs per module).
* **Image:** `ghcr.io/islandora/ci:<minor>-php<php>`. When Islandora hasn't published that tag yet (typically the next major), the job builds it from [Islandora/islandora_ci](https://github.com/Islandora/islandora_ci)'s Dockerfile (from the `<minor>.x-dev` branch for a major without a stable release), which adds a few minutes. If that build fails, a next-major job reports it as a warning. It switches to the published image as soon as one exists.

The run's summary page shows the computed matrix.

#### Parameters
* `module_name` (Required) Machine name of the module (the name of its `.info.yml` file).
* `install_chromedriver` (Optional, default `false`) Start a Chromedriver container. Only `FunctionalJavascript` tests need it; `Unit`, `Kernel` and `Functional` tests don't.
* `minors_per_major` (Optional, default `2`) At most how many of the newest supported, released minors of each major to test.
* `include_next_major` (Optional, default `true`) Also test the next major before its first stable release (non-blocking).
* `drupal_versions` (Optional, default empty) Override: JSON array of Drupal minors, e.g. `'["10.6"]'`. Empty means computed as above.
* `php_versions` (Optional, default empty) Override: JSON array of PHP versions, e.g. `'["8.4"]'`. Empty means every version each minor allows.
* `repository`, `ref` (Optional, default empty) Test another repository (`owner/name`) at a branch, tag or SHA instead of the calling one. Used by the weekly run.
* `timeout_minutes` (Optional, default `30`) Timeout for each job.

#### Branch protection
Require the check named **`result`** (shown as `<caller job> / result`, e.g. `islandora-module-ci / result`), not the `PHP x | Drupal y` jobs. Their names change whenever a Drupal minor is added or dropped; `result` fails if the matrix couldn't be computed or any blocking job failed.

#### Requirements
* Tests under `tests/src/Unit`, `tests/src/Kernel`, `tests/src/Functional` or `tests/src/FunctionalJavascript`. A module without tests still gets a green check, which then means only that the image's checks passed.
* Nothing installs the module's Composer dependencies: every module it depends on must already be in the image.
* For the next major to install the module at all, its `.info.yml` `core_version_requirement` must include it (e.g. `^10 || ^11 || ^12`).
* The matrix job needs `updates.drupal.org`, `git.drupalcode.org` and `ghcr.io`. If one is down or a format it reads changes, the matrix job fails with an error that names the URL (`result` is red) instead of testing the wrong versions. One exception: if core's tested PHP versions can't be read, each Drupal minor is tested on its lowest allowed PHP only, with a warning, rather than on a PHP that core may not support.

### gitlab-mirror.yml
Mirrors a pushed branch or tag of a module to its drupal.org project (`git.drupalcode.org/project/<drupal_project>`). The job is green only if drupal.org ends up at exactly the pushed commit; a refused push (expired token, or commits on drupal.org that GitHub lacks) fails it with an error that says which. It replaces the copies of `SvanBoxel/gitlab-mirror-and-ci-action`, which showed a green check even when nothing was mirrored.

```yaml
name: Mirror to drupal.org

on:
  push:
    branches: [ '[0-9]+.x', '[0-9]+.[0-9]+.x' ]   # release branches, e.g. 1.x, 2.0.x
    tags: [ '*' ]

permissions:
  contents: read

jobs:
  mirror:
    uses: digitalutsc/reusable_workflows/.github/workflows/gitlab-mirror.yml@main
    with:
      drupal_project: my_module
      gitlab_username: project_12345_bot
    secrets: inherit
```

* **`drupal_project`:** the project's machine name on drupal.org.
* **`gitlab_username`:** the user that goes with the token, e.g. the project's bot user (`project_<id>_bot`).
* **Secret `GITLAB_PASSWORD`:** a drupal.org GitLab access token with `write_repository`, stored in the module repository (Settings → Secrets and variables → Actions). drupal.org access tokens expire; when this one does, the job turns red instead of silently skipping the mirror.

Which refs are mirrored is set by the caller's `on: push` filters: release branches and tags as above, so feature branches stay on GitHub. A tag is pushed as itself (annotated tags keep their message), so tagging on GitHub publishes the tag on drupal.org. The push is never forced, and branch deletions are not mirrored. GitLab CI is not triggered or polled; `islandora-module-ci.yml` tests the module on GitHub.

### weekly-modules.yml
Every Monday (and on demand from the Actions tab) runs `islandora-module-ci.yml` against the release branch of every module listed in the file. Modules' own `ci.yml` only runs on push and pull request, so without this a new Drupal release goes untested in repositories nobody is working on. Add or remove modules by editing the list.

GitHub disables a scheduled workflow after 60 days without activity in its repository; merging a Dependabot pull request (below) counts as activity. If the schedule was disabled, re-enable it from the Actions tab.

### dependabot.yml
Monthly pull requests that update the actions pinned in these workflows (e.g. `actions/checkout`).

# Fork notes

This fork adds `hindsight.projectKey` (`HINDSIGHT_PROJECT_KEY`) so repositories
with the same directory name can use distinct Hindsight tags and mental models:

```yaml
# <repo>/.omp/config.yml
hindsight:
  projectKey: ogloba/gc-egiftcard/web
```

Without it, the tag is `project:<repository-root-basename>` and two `web`
checkouts share one scope.

## Upstream updates

`Sync upstream` merges `can1357/oh-my-pi` main daily and opens an issue when the
merge conflicts. `Build fork binary` then builds `omp-darwin-arm64` on
`macos-15`. Download the latest artifact with:

```sh
gh run download -R darryladr/oh-my-pi -n omp-darwin-arm64
```

Install the downloaded `omp` and set `update.auto: false`; otherwise omp's
updater replaces this build with upstream and the patch disappears.

Upstream PR: add `hindsight.projectKey` under `hindsight.*` and drop this fork
once merged.

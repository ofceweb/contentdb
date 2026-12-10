# AGENTS.md

`contentdb` is the declaration log and the authors reference of the content database (OFCE, CEPII, IFE). It holds data and three workflows, and **no logic**: the checks and the collection live in the R package `ofceweb` (`R/check_registry.R`, `R/check_authors.R`, `R/collect_contents.R`, schemas `inst/schema/declaration-1.0.json` and `inst/schema/authors-1.0.json`). See `README.md` for the declaration format, in French.

## Where things live

- `registry/{annee}/{id}.json`: one declaration per content. `{annee}` is the year of first publication and never changes.
- `authors.yml`: the authors reference, one record per author (`id` `prenom-nom`, `name`, optional `aliases` and `orcid`). The collection matches every name of a manifest's `authors` against it to fill `author_ids`. Person data (email, status, photo) belongs to the institute's team base, not here.
- `.github/workflows/check-authors.yml`: on every push and pull request touching `authors.yml`, writes the previous version (`git show <before>:authors.yml`, empty when there is none) to `authors-before.yml` and calls `ofceweb::check_authors_ci()`.
- `.github/workflows/check-registry.yml`: on every push and pull request, lists files deleted from `registry/` (`git diff --no-renames --diff-filter=D`) and calls `ofceweb::check_registry_ci()`.
- `.github/workflows/collect.yml`: on a push to `main` touching `registry/` or `authors.yml`, every six hours at minute 17 (`17 */6 * * *`; GitHub often runs scheduled workflows late or skips them, the next run catches up) and on `workflow_dispatch` (no input), one run at a time (`concurrency`, no cancel). Calls `ofceweb::collect_contents_ci()` with the online base (`vars.CONTENTS_URL`) as previous base and writes `publish/contents.json`, so that only the base is ever published. Then uploads `publish/` with `ofceweb/ssh-deploy@v1` (secrets `SSH_USER`/`SSH_KEY`, `server-dir: ./`: the account `ofceslud-contentdb` lands in the base's folder; the action leaves its list `.ssh-deploy-files.txt` next to the base and deletes a file it had uploaded that is missing from `publish/`, so it must only run after a successful collection), then downloads the public URL (cache-busting `?run=`) and checks with `cmp` that it serves `publish/contents.json`. Full collection on every run: no `collector-state.json`. `collect_contents_ci()` also writes `collect-report.json`; the step "Rapport de collecte" (`if: always()` once R is installed, `PUBLISHED` = outcome of the check step) calls `ofceweb::collect_report_ci()`, which writes the step summary and keeps the issue "Rapport de collecte" (label `rapport-de-collecte`) up to date, mentioning `vars.REPORT_MENTIONS`. Needs `permissions: issues: write`. When R or `ofceweb` could not be installed, the shell step "Signaler un échec avant le rapport" comments on that issue with `gh` instead (once per failure streak: after its comment, it appends the marker `<!-- ofceweb-collect-fallback -->` to the issue body and does nothing while the body carries it; the next successful `collect_report_ci()` rewrites the body without it).
- Never committed here: the aggregated base `contents.json` (published on the hosting over SSH by the collection). Its folder on the hosting also holds a hand-made `.htaccess` (`Options -Indexes`) that hides the folder listing; `ofceweb/ssh-deploy` leaves it alone, since it only deletes files from its own list.

## Rules

- An `id` of `authors.yml` is never deleted or renamed (the team base and author pages reference it): on a name change, edit `name` and add the old name to `aliases`.
- A file in `registry/` is never deleted or moved. A new declaration of the same content edits its file (`status`, `declared_at`, `declared_by`, or `manifest_url` for a new version); Git history is the log.
- Commits `Declare <id>` come from `ofceweb`: `deploy_wp()`/`deploy_pb()` declare a WP or PB on its production deploy, through the GitHub API, with the deployer's token (`ofceweb/R/declare_content.R`). Any change to how a deploy declares goes there.
- A direct push to `main` is allowed: the check runs after the fact and a bad declaration is fixed by a new commit. GitHub cannot reject a push based on a workflow.
- A rule change goes into `ofceweb` (function, schema, examples, tests), then into `README.md` here.
- The only logic kept here is the shell step "Signaler un échec avant le rapport" of `collect.yml`: it runs exactly when R or `ofceweb` is unavailable, so it cannot live in the package. Keep it minimal; anything else about the report goes into `ofceweb::collect_report_ci()`.
- The collection never publishes when the online base is unreachable or unreadable (it would drop every reused record): the fix for a corrupted online base is to delete it from the hosting, not to bypass the check.

## Commands

- Check locally: `Rscript -e 'ofceweb::check_registry(".")'` and `Rscript -e 'ofceweb::check_authors("authors.yml")'` (need `ofceweb` and `jsonvalidate`).

## Release summary

This is an update release, 1.0.1 to 1.1.0. It changes how the package reports
errors and warnings. No function signatures change and no exports are added or
removed.

* An HTTP error from The Odds API (401, 422, 429) used to be returned as a
  one-row data frame of the error body in most wrappers. Every request now
  raises an error of class `oddsapiR_http_error` on any non-2xx answer; the
  wrapper reports it and returns an empty data frame.
* The API key is now scrubbed from every error message and from re-raised
  warnings, not only from the two status checks.
* A warning during parsing no longer cuts a result short to an empty data
  frame. Warnings are now R warnings of class `oddsapiR_warning`, not
  messages, so `suppressMessages()` no longer hides them. This is a behavior
  change for callers; NEWS.md gives the replacement call.
* `inst/CITATION` is now included in the built package (a `.Rbuildignore`
  pattern dropped it before).
* rvest is no longer imported. utils is added to Imports and withr to Suggests.
* The tests now replay recorded API responses, so the suite runs without an
  API key or network access.

## Test environments

* GitHub Actions R-CMD-check (`--as-cran`) on commit cc181f5, the last commit
  before the version bump: run 46070871833, 4 jobs: macOS (release), Windows
  (release), Ubuntu (release), Ubuntu (devel). Run 45567403497, 2 jobs:
  macOS (release), Ubuntu (release).
* R-hub: the latest run is 32705175437 on commit 2b4199b (2026-08-24; Linux,
  macOS and Windows, R-devel; all passed). It trails head by 30 commits,
  including every R code change in this release, so it does not cover 1.1.0.
* win-builder was not used (unreachable since 2026-11-24).

A local `R CMD check --as-cran` (R 4.6.0) and an R-hub run will be re-run on
the final commit at submission.

Both GitHub Actions and R-hub set `ODDS_API_KEY` from a repository secret, so
these runs check the package with an API key. The CRAN condition that broke
1.0.0 (no key, `--run-donttest`) is not covered by them. It must be checked
once, on the final commit, before submission.

## R CMD check results

0 errors | 0 warnings | 0 notes on all 4 GitHub Actions jobs of run
46070871833 (`Status: OK`; tests `[ FAIL 0 | WARN 0 | SKIP 0 | PASS 437 ]`).

## Reverse dependencies

There are no reverse dependencies (checked 2026-11-29 with
`tools::package_dependencies("oddsapiR", reverse = TRUE, which = "most")`
against CRAN).

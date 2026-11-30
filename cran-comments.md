## Release summary

This is an update release, 1.0.1 to 1.1.0. It changes how the package reports
errors and warnings. No function signatures change and no exports are added or
removed.

* An HTTP error from The Odds API (401, 422, 429) used to be returned as a
  one-row data frame of the error body in most wrappers. Every request now
  raises an error of class `oddsapiR_http_error` on any non-2xx answer; the
  wrapper reports it and returns an empty data frame.
* The API key is now scrubbed from every error message and from re-raised
  warnings. In 1.0.1, a network or parse error message could print it.
* A warning during parsing no longer cuts a result short to an empty data
  frame. Warnings are now R warnings of class `oddsapiR_warning`, not
  messages, so `suppressMessages()` no longer hides them. This is a behavior
  change for callers; NEWS.md gives the replacement call.
* `inst/CITATION` is now included in the built package (a `.Rbuildignore`
  pattern dropped it before).
* rvest is no longer imported. utils is added to Imports and withr to Suggests.
* New tests replay recorded API responses, so they run without an API key or
  network access. The live-API tests run only when a key is set. Both kinds
  are skipped on CRAN.

## Test environments

* GitHub Actions R-CMD-check (`--as-cran`) on commit cc181f5, the last commit
  before the version bump: run 46070871833, 4 jobs: macOS (release), Windows
  (release), Ubuntu (release), Ubuntu (devel). Run 45567403497, 2 jobs:
  macOS (release), Ubuntu (release).
* R-hub: the latest run is 32705175437 on commit 2b4199b (2026-08-24; Linux,
  macOS and Windows, R-devel; all passed). It is 30 commits behind cc181f5
  and predates every R code change in this release, so it does not cover
  1.1.0.

Both GitHub Actions and R-hub set `ODDS_API_KEY` from a repository secret, so
these runs check the package with an API key. The CRAN condition that broke
1.0.0 (no key, `--run-donttest`) is not covered by them. Before submission, a
local `R CMD check --as-cran --run-donttest` (R 4.6.0) with no API key and an
R-hub run will be done on the final commit and recorded here.

## R CMD check results

0 errors | 0 warnings | 0 notes on all 4 GitHub Actions jobs of run
46070871833 (`Status: OK`; tests `[ FAIL 0 | WARN 0 | SKIP 0 | PASS 437 ]`).

## Reverse dependencies

There are no reverse dependencies (checked 2026-11-29 with
`tools::package_dependencies("oddsapiR", reverse = TRUE, which = "most")`
against CRAN).

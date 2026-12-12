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
* rvest is no longer imported. utils is added to Imports and withr to Suggests,
  and testthat now requires (>= 3.1.9).
* New tests replay recorded API responses, so they run without an API key or
  network access. The live-API tests run only when a key is set. Both kinds
  are skipped on CRAN.

## Test environments

* GitHub Actions R-CMD-check (`--as-cran`) on commit cc181f5, the last commit
  before the version bump: run 46070871833, 4 jobs: macOS (release), Windows
  (release), Ubuntu (release), Ubuntu (devel). Run 45567403497, 2 jobs:
  macOS (release), Ubuntu (release). On 7bcd42d (below): push run
  46337699882, macOS (release) and Ubuntu (release), `Status: OK`, tests
  `[ FAIL 0 | WARN 0 | SKIP 0 | PASS 437 ]`.
* R-hub v2 run 46428531878 (2026-11-30) on commit 7bcd42d, the version bump
  (it changes DESCRIPTION, NEWS.md and build-ignored files after cc181f5)
  and the head that differs from the submitted commit only in this file:
  Linux, macOS and Windows, R-devel, all `Status: OK`. Tests on each:
  `[ FAIL 0 | WARN 0 | SKIP 26 | PASS 382 ]`; R-hub does not set
  `NOT_CRAN`, so the 26 tests that call `skip_on_cran()` are skipped there,
  as on CRAN.

Both GitHub Actions and R-hub set `ODDS_API_KEY` from a repository secret, so
these runs check the package with an API key. The CRAN condition that broke
1.0.0 (no key, `--run-donttest`) is covered by a local check:

* Local Windows 10 x64, R 4.6.0 (ucrt), on 613bdba, checked 2026-12-11, which
  differs from the submitted commit only in this file: `R CMD check
  --as-cran --timings --run-donttest` on the tarball built from a clean
  `git archive` export, with no `ODDS_API_KEY`, an empty user `.Renviron`,
  `NOT_CRAN` unset and `_R_CHECK_CRAN_INCOMING_REMOTE_=true`: `Status: OK`.
  Tests `[ FAIL 0 | WARN 0 | SKIP 26 | PASS 382 ]`; the network
  examples are `@examplesIf has_toa_key()`, so without a key they are
  skipped and make no request.

## R CMD check results

0 errors | 0 warnings | 0 notes on all 4 GitHub Actions jobs of run
46070871833 (`Status: OK`; tests `[ FAIL 0 | WARN 0 | SKIP 0 | PASS 437 ]`)
and on all 3 R-hub jobs of run 46428531878; 0 errors | 0 warnings | 0 notes
in the local keyless check on 613bdba.

## Reverse dependencies

There are no reverse dependencies (checked 2026-12-11 with
`tools::package_dependencies("oddsapiR", reverse = TRUE, which = "all")`
against CRAN).

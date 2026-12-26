# **Find in-play and upcoming events for a sport through the Odds API**

**Get the list of in-play and pre-match events for a sport.**

Returns a list of events without odds. The `id` returned here is the
`event_id` consumed by
[`toa_event_odds()`](https://oddsapiR.sportsdataverse.org/reference/toa_event_odds.md)
and
[`toa_event_markets()`](https://oddsapiR.sportsdataverse.org/reference/toa_event_markets.md).

**Usage quota cost:** Free. This endpoint does not count against your
quota.

## Usage

``` r
toa_sports_events(
  sport_key,
  date_format = "iso",
  event_ids = NULL,
  commence_time_from = NULL,
  commence_time_to = NULL,
  include_rotation_numbers = FALSE
)
```

## Arguments

- sport_key:

  (*string*, required): The `sport_key` to look up events for. See
  [`toa_sports()`](https://oddsapiR.sportsdataverse.org/reference/toa_sports.md)
  for a full lookup of `sport_key` values.

- date_format:

  (*string*, optional): Format of returned timestamps. Options are `iso`
  (default) or `unix`.

- event_ids:

  (*string*, optional): Comma-separated list of event ids to filter the
  response to. Defaults to `NULL` (all events).

- commence_time_from:

  (*string*, optional): Filter to events that commence on and after this
  ISO 8601 timestamp (e.g. `2023-09-09T00:00:00Z`).

- commence_time_to:

  (*string*, optional): Filter to events that commence on and before
  this ISO 8601 timestamp (e.g. `2023-09-09T00:00:00Z`).

- include_rotation_numbers:

  (*logical*, optional): If `TRUE`, include the `home_rotation` and
  `away_rotation` columns when available. Defaults to `FALSE`.

## Value

A tibble with one row per event:

|  |  |  |
|----|----|----|
| col_name | types | description |
| id | character | Unique event id. Use as `event_id` elsewhere. |
| sport_key | character | Sport key, e.g. `basketball_nba`. |
| sport_title | character | Human-readable sport title, e.g. `NBA`. |
| commence_time | character | Event start time (ISO 8601 string or unix seconds). |
| home_team | character | Home team name. |
| away_team | character | Away team name. |
| home_rotation | integer | Home rotation number (only when `include_rotation_numbers = TRUE`). |
| away_rotation | integer | Away rotation number (only when `include_rotation_numbers = TRUE`). |

## See also

[`toa_sports()`](https://oddsapiR.sportsdataverse.org/reference/toa_sports.md)
to discover `sport_key` values,
[`toa_event_odds()`](https://oddsapiR.sportsdataverse.org/reference/toa_event_odds.md)
to pull odds for a specific event by its `id`, and
[`toa_event_markets()`](https://oddsapiR.sportsdataverse.org/reference/toa_event_markets.md)
to see available market keys per bookmaker. Part of the
[SportsDataverse](https://sportsdataverse.org/).

Other The Odds API: Sports & Events:
[`toa_sports()`](https://oddsapiR.sportsdataverse.org/reference/toa_sports.md),
[`toa_sports_participants()`](https://oddsapiR.sportsdataverse.org/reference/toa_sports_participants.md),
[`toa_sports_scores()`](https://oddsapiR.sportsdataverse.org/reference/toa_sports_scores.md)

## Examples

``` r
# \donttest{
   try(toa_sports_events(sport_key = 'basketball_nba'))
#> ── Sports Events data from the-odds-api.com ────────── oddsapiR 1.1.0 ──
#> ℹ Data updated: 2026-12-26 22:59:40 UTC
#> ℹ Odds API quota: 4615487 used, 384513 remaining (last call cost 0)
#> # A tibble: 8 × 6
#>   id             sport_key sport_title commence_time home_team away_team
#>   <chr>          <chr>     <chr>       <chr>         <chr>     <chr>    
#> 1 9309de3312832… basketba… NBA         2026-12-26T2… Atlanta … Charlott…
#> 2 6d44f442ccd62… basketba… NBA         2026-12-26T2… Utah Jazz Indiana …
#> 3 d9c0710852c86… basketba… NBA         2026-12-26T2… Brooklyn… New Orle…
#> 4 a6fc2e76df6f3… basketba… NBA         2026-12-27T0… Orlando … Toronto …
#> 5 3301eda55963f… basketba… NBA         2026-12-27T0… Chicago … Detroit …
#> 6 c93e7c4124ded… basketba… NBA         2026-12-27T0… Dallas M… Phoenix …
#> 7 ab2c8ee57af00… basketba… NBA         2026-12-27T0… Los Ange… Memphis …
#> 8 1d08c42d1c7e9… basketba… NBA         2026-12-27T2… Houston … Oklahoma…
# }
```

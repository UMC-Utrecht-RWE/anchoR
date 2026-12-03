# Stack every row's nested episodes into one long table

Stack every row's nested episodes into one long table

## Usage

``` r
stack_episodes(episode_list)
```

## Arguments

- episode_list:

  The `.episodes` list-column of `window_dt`.

## Value

A data.table with `.row` (the `window_dt` row it came from) and
`start_episode`/`end_episode` Dates, in the original episode order.

# Keep the episodes `episode_select` asks for

Keep the episodes `episode_select` asks for

## Usage

``` r
select_episodes(episodes, anchor, episode_select)
```

## Arguments

- episodes:

  Output of
  [`stack_episodes()`](https://umc-utrecht-rwe.github.io/anchoR/reference/stack_episodes.md).

- anchor:

  Anchor Date per `window_dt` row.

- episode_select:

  `"CURRENT"`, `"PRIOR"` or `"CURRENT_AND_PRIOR"`.

## Value

The selected episodes, ordered by row, then current before prior, then
original episode order.

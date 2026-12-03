# Find the "outside all episodes" gaps of every row

Within each row's search range, returns the parts not covered by any of
that row's episodes. An episode always fences the gaps around it, even
one that contains the anchor itself.

## Usage

``` r
outside_all_gaps(episodes, range_a, range_b)
```

## Arguments

- episodes:

  Output of
  [`stack_episodes()`](https://umc-utrecht-rwe.github.io/anchoR/reference/stack_episodes.md).

- range_a, range_b:

  Search range bounds per `window_dt` row (order-independent).

## Value

A data.table with `.row`, `window_start`, `window_end`, ordered by row,
then gap position.

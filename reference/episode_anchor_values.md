# Look up each row's anchor date from the column its metadata names

Look up each row's anchor date from the column its metadata names

## Usage

``` r
episode_anchor_values(window_dt, col_col)
```

## Arguments

- window_dt:

  A data.table with the column named by `col_col`.

- col_col:

  `"anchor_start_col"` or `"anchor_end_col"`.

## Value

A Date vector, one value per row.

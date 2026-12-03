# Build the border-offset windows of every selected episode

The offsets and caps come from metadata, so all persons of one variable
share them. Each distinct setting is handled in one
[`episode_windows()`](https://umc-utrecht-rwe.github.io/anchoR/reference/episode_windows.md)
call over all of its episodes, then capped.

## Usage

``` r
border_offset_windows(selected, window_dt)
```

## Arguments

- selected:

  Output of
  [`select_episodes()`](https://umc-utrecht-rwe.github.io/anchoR/reference/select_episodes.md).

- window_dt:

  The engine's input, for the per-row offsets and caps.

## Value

A data.table with `.row`, `window_start`, `window_end`, ordered by
selected episode, then region.

# Classify episodes relative to the anchor

The "current" episode is the one containing `anchor` (assumes a person's
episodes don't overlap). "Prior"/"future" are normally relative to that
one current episode's own bounds: an episode entirely before the current
one's start is "prior", one entirely after the current one's end is
"future". If there is no current episode at all, prior/future fall back
to being directly relative to `anchor` itself (ended before it / starts
after it). When several episodes contain the anchor, the first one sets
the reference bounds.

## Usage

``` r
classify_episodes(episodes, anchor)
```

## Arguments

- episodes:

  A data.table with `start_episode`/`end_episode` columns, one row per
  episode, and optionally `.row`.

- anchor:

  The anchor Date: a single value, or one per `.row`.

## Value

A copy of `episodes` with an `episode_class` column, one of `"current"`,
`"prior"`, `"future"`, or `NA` (an episode that is none of the three,
e.g. one that overlaps the current episode despite the no-overlap
assumption).

## Details

Works on one person's episodes or, with a `.row` column, on the stacked
episodes of many `window_dt` rows at once (see
[`stack_episodes()`](https://umc-utrecht-rwe.github.io/anchoR/reference/stack_episodes.md)),
each classified against its own row's anchor.

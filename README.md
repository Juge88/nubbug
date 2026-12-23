# Nub Bug updates

The Nub Bug checks `version.json` here every 6 hours. When `build` is
bigger than the build it's running, it downloads `url`, checks the MD5,
installs it and restarts (never during a game or race). If a new version
crashes before it has run for 90 seconds, the bug goes back to the old one.

## Trophy pictures

`cups/<sport>.png` is the championship trophy the bug shows when Nub's team or
driver wins the title (nascar, nfl, nhl, f1, nba, wnba, mlb). It needs a
see-through background. With no picture there, the bug draws its own cup.

- `cups/nascar.png`: from ["NASCAR Bill France Cup 2021"](https://commons.wikimedia.org/wiki/File:NASCAR_Bill_France_Cup_2021.jpg)
  by TaurusEmerald on Wikimedia Commons, licensed
  [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Changes:
  background removed, resized, brightened. This version is under the same license.

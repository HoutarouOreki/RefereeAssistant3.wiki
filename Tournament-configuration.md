// very work in progress

A tournament configuration is structured as follows:
```
tournament name
do failed scores count? [yes/no]
###
tournament stage name|||match proceedings parameters|||score required to win
// more stages
###
some custom functions (like penalties for being late, to do)
```

// lacks room name settings, todo

Example:
```
osu! Asia Oceania Tournament
yes
###
Group Stage|||Roll BL BW PW PL PW PL PW PL PW PL TB|||5
Grand Finals|||Free1 Warm1 Warm2 Roll BL BW PW PL PW PL BL BW PW PL B1 PW PL PW PL PW TB|||7
###
todo
```
***


Parameter|Function
---------|--
WARMx       |`x` selects warmup
Roll     |rolls happen
Px       |`x` picks
Bx       |`x` bans
TB       |tiebreaker happens
FREEx    |free point for `x`

Capitalization doesn't matter.

`x` can be replaced with `1`, `2`, `W` or `L`.

`1` is team 1 (red) and `2` is team 2 (blue).

`W` is roll winner and `L` is the other team.
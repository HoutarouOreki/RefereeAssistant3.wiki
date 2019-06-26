// very work in progress, may be completely redone

Tournament configuration files are placed inside `%APPDATA%/RefereeAssistant3/Tournaments/<tournamentFolder>`.

The folder is structured as presented:
- `configuration.txt`
- `stages.txt`
- `teams.txt`
---
The `configuration.txt` file is structured as follows:
```
tournament name
do failed scores count? [yes/no]
```
Example:
```
osu! Asia Oceania Tournament
yes
```
---
The `stages.txt` file:
```
tournament stage name|||room name|||match proceedings parameters|||score required to win
mappool
###
next stage name...
```
Example:
```
Group Stage|||Roll BL BW PW PL PW PL PW PL PW PL TB|||5
// todo
###
Grand Finals|||Free1 Warm1 Warm2 Roll BL BW PW PL PW PL BL BW PW PL B1 PW PL PW PL PW TB|||7
// todo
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
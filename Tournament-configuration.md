
// very work in progress, may be completely redone

Tournament configuration files are placed inside
`%APPDATA%/RefereeAssistant3/tournaments/<tournamentFolder>`.

The folder is structured as presented:
- `configuration.txt`
- `stages.txt`
- `teams.txt`

`configuration.txt`
---
```
tournament name
do failed scores count? [yes/no]
```
Example:
```
osu! Asia Oceania Tournament
yes
```
`stages.txt`
---
```
tournament stage name|||room name|||match proceedings parameters|||score required to win
// mappool:
MapCode|||MapId|||Map Artist - Title [Difficulty]|||Mod
// repeat for each map
###
// repeat for each stage
```
In the room name string, use `TEAM1` and `TEAM2` where a respective team's name should be placed.

Example:
```
Group Stage|||o!AOT: (TEAM1) vs (TEAM2)|||Roll BL BW PW PL PW PL PW PL PW PL TB|||5
NM1|||42352|||Lady Gaga - Bad Romance [Extra]|||NM
HD1|||1070437|||Dave Rodgers - Deja Vu [Multi Track Drifting]|||HD
FM1|||432783249|||Kansas - Carry on Wayward [Supernatural]|||FM
###
Grand Finals|||o!AOT: (TEAM1) vs (TEAM2)|||Free1 Warm1 Warm2 Roll BL BW PW PL PW PL BL BW PW PL B1 PW PL PW PL PW TB|||7
NM1|||42352|||Lady Gaga - Bad Romance [Extra]|||NM
HD1|||1070437|||Dave Rodgers - Deja Vu [Multi Track Drifting]|||HD
FM1|||432783249|||Kansas - Carry on Wayward [Supernatural]|||FM
```
Match script parameter|Function
---------|--
WARMx    |`x` selects warmup
Roll     |rolls happen
Px       |`x` picks
Bx       |`x` bans
TB       |tiebreaker happens
FREEx    |free point for `x`

Capitalization doesn't matter.

`x` can be replaced with `1`, `2`, `W` or `L`.

`1` is team 1 (red) and `2` is team 2 (blue).

`W` is roll winner and `L` is the other team.

`teams.txt`
---
```
team name:captain,player2,player3,player4
```
example:
```
Team Red:Houtarou Oreki,Doge,Reddy
WeHaveNoName:xxThomaSxx,Kujo Qtaro,Takumi_Fujiwara,Red
SomeOtherTeam:corolla,james,Cookiezi,HDHR
```

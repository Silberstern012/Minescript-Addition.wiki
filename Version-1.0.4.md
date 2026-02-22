Functions of version 1.0.4:

## Break and Place

> breakBlock(x, y, z)
- it breakes the block at the given position
- you must be near this block but must not look at it

> placeBlock(x, y, z)
- it places the block from your main at the given position
- you must be near this block but must not look at it

> placeOffBlock(x, y, z)
- it places the block from your offhand at the given position
- you must be near this block but must not look at it

## Scoreboard

> getScoreboards()
- Returns all information from the scoreboards as json

> getScoreboard(board)
- Returns all information from the selected scoreboard as json
- available boards are:
- `sidebar`, `list`, `belowname`
- example: `getScoreboard("sidebar")`

> getBossbars()
- Returns all information from the bossbars as json


Automatically installing extension file

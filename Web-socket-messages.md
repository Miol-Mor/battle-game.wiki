Units params are needed on a client to show them to player.  
#### Examples of messages:  
{"cmd": "turn"}  
{"cmd": "field", "row_n": 6, "col_n": 8, "hexs" : [...], "state": "attack"}

* **P** - Player
* **S** - Server

| Command    | Dir.   | Message                                   | Comment |
| ---------- | ------ | ----------------------------------------- | -------------------
| login      | P → S  | {}                   | I want to play |
| field      | S → P  | {<br>  "cmd": "field",<br>  "row_n": 6,<br>  "col_n": 8,<br>  "hexes": [<br>    { "y": 0, "x": 0 },<br>    { "y": 0, "x": 1, "unit": { "player": 1, "hp": 10, "damage": [2, 5], "speed": 3 } },<br>    { "y": 1, "x": 0, "content": { "type": "wall" } },<br>    ... <br>  ] <br>}     | P1 - left player, P2 - right player |
| turn       | S → P  | {"cmd": "turn", "state": "select_unit"}  | Your turn, bro |
| move       | P → S  | {<br> "cmd": "move",<br> "from": {"y": 0, "x": 0},<br> "to": {"y": 1, "x": 2} <br>}       | from_y, from_x, to_y, to_x |
| moving     | S → P  | {"cmd": "moving", "coords": [<br> {"y": 0, "x": 0},<br> {"y": 0, "x": 1},<br> {"y": 0, "x": 2},<br> {"y": 1, "x": 2}, <br>"state": "attack"<br>]} <br> | |
| attack     | P → S  | {<br> "cmd": "attack",<br> "from": {"y": 0, "x": 0},<br> "to": {"y": 1, "x": 2} <br>}       | from_y, from_x, to_y, to_x |
| attacking  | S → P  | {"cmd": "attacking", "coords": {<br> "from": {"y": 0, "x": 0},<br> "to": {"y": 1, "x": 2} },<br> "changes": {<br> "hurt": [Hex1, Hex2...],<br> "die": [Hex3], <br>"state": "wait" <br>} }      | Changes after turn to redraw |
| error      | S → P  | {"cmd": "error", "message": "move", "state": "action"} <br> or <br> {"cmd": "error", "message": "attack", "state": "wait"} | Error types |
| end        | S → P  | {}                                       | End of game |

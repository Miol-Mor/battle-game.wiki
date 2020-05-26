Units params are needed on a client to show them to player.  
Examples of messages:  
{"cmd": "turn"}  
{"cmd": "field", "row_n": 6, "col_n": 8, "hexs" : [...]}

* **P** - Player
* **S** - Server

| Command    | Dir.   | Message                                   | Comment |
| ---------- | ------ | ----------------------------------------- | -------------------
| login      | P → S  | {}                   | I want to play |
| field      | S → P  | {<br>  "row_n": 6,<br>  "col_n": 8,<br>  "hexs": [<br> { "y": 0, "x": 0, "content": null, "unit": { "player": 1, "hp": 10, "attack": [2, 5], "speed": 3 } },<br> { "y": 0, "x": 1, "content": "wall", "unit": {} },<br> ... <br>] <br>}     | P1 - left player, P2 - right player |
| turn       | S → P  | {}  | Your turn, bro |
| move       | P → S  | {<br> "coords": {<br> "from": {"y": 0, "x": 0},<br> "to": {"y": 1, "x": 2} <br>} <br>}       | from_y, from_x, to_y, to_x |
| attack     | P → S  | {"coords": [1, 2, 1, 3]}       | from_y, from_x, to_y, to_x |
| change     | S → P  | {"type": "move", "coords": [ {"y": 0, "x": 0}, {"y": 0, "x": 1}, {"y": 0, "x": 2}, {"y": 1, "x": 2} ]} <br> or <br> {"type": "attack", "coords": [1, 2, 1, 3], "result": "hurt", "changes": [<br> { "pos": [1, 3], "params": {"hp": 9} } <br>]} <br> or <br> {"type": "attack", "coords": [1, 2, 1, 3], "result": "die"}           | Changes after turn to redraw |
| error      | S → P  | {"err": "move"} <br> or <br> {"err": "attack"} | Error types |
| end        | S → P  | {}                                       | End of game |

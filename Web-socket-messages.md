Units params are needed on a client to show them to player.

* **P** - Player
* **S** - Server

| Command    | Dir.   | Message                                   | Comment |
| ---------- | ------ | ----------------------------------------- | -------------------
| login      | P → S  | {}                   | I want to play |
| field      | S → P  | {<br>  "row_n": 6,<br>  "col_n": 8,<br>  "walls": [ [1, 2], [2, 5], [4, 1] ]<br>}     | Walls coordinates - [y, x] |
| units      | S → P | {<br>  "P1": [<br> {<br> "pos": [0, 0], <br> "params": {"hp": 10, "damage": [2, 5], "speed": 3} <br>}, <br> {<br> "pos": [1, 0], <br> "params": {"hp": 8, "damage": [3, 4], "speed": 5} <br>} <br>], <br> "P2": [<br> {<br> "pos": [5, 7], <br> "params": {"hp": 5, "damage": [1, 5], "speed": 6} <br>}, <br> {<br> "pos": [4, 7], <br> "params": {"hp": 12, "damage": [2, 3], "speed": 4} <br>} <br>]                 | P1 - left player, P2 - right player |
| turn       | S → P  | {}  | Your turn, bro |
| move       | P → S  | {"coords": [0, 0, 1, 2]}       | from_y, from_x, to_y, to_x |
| attack     | P → S  | {"coords": [1, 2, 1, 3]}       | from_y, from_x, to_y, to_x |
| change     | S → P  | {"type": "move", "coords": [ [0, 0], [0, 1], [0, 2], [1, 2] ]} <br> or <br> {"type": "attack", "coords": [1, 2, 1, 3], "result": "hurt", "changes": [<br> { "pos": [1, 3], "params": {"hp": 9} } <br>]} <br> or <br> {"type": "attack", "coords": [1, 2, 1, 3], "result": "die"}           | Changes after turn to redraw |
| error      | S → P  | {"err": "move"} <br> or <br> {"err": "attack"} | Error types |
| end        | S → P  | {}                                       | End of game |

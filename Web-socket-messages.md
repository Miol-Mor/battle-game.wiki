All messages are in [JSON](https://www.json.org/json-en.html) format

*** 

Table of contents
* [Client messages](https://github.com/Miol-Mor/battle-game/wiki/Web-socket-messages#client-messages)
    * [Click](https://github.com/Miol-Mor/battle-game/wiki/Web-socket-messages#click)
* [Server messages](https://github.com/Miol-Mor/battle-game/wiki/Web-socket-messages#server-messages)
    * [Field](https://github.com/Miol-Mor/battle-game/wiki/Web-socket-messages#field)
    * [Selecting](https://github.com/Miol-Mor/battle-game/wiki/Web-socket-messages#selecting)
    * [Deselecting](https://github.com/Miol-Mor/battle-game/wiki/Web-socket-messages#deselecting)
    * [Moving](https://github.com/Miol-Mor/battle-game/wiki/Web-socket-messages#moving)
    * [Attacking](https://github.com/Miol-Mor/battle-game/wiki/Web-socket-messages#attacking)
    * [State](https://github.com/Miol-Mor/battle-game/wiki/Web-socket-messages#state)
    * [Error](https://github.com/Miol-Mor/battle-game/wiki/Web-socket-messages#error)
* [Complex types](https://github.com/Miol-Mor/battle-game/wiki/Web-socket-messages#complex-types)
    * [Point](https://github.com/Miol-Mor/battle-game/wiki/Web-socket-messages#point)
    * [Hex](https://github.com/Miol-Mor/battle-game/wiki/Web-socket-messages#hex)
    * [Changes](https://github.com/Miol-Mor/battle-game/wiki/Web-socket-messages#changes)
* [Old stuff](https://github.com/Miol-Mor/battle-game/wiki/Web-socket-messages#old-stuff)

*** 

## Client messages
### Click
Coordinates of hex where player has been clicked 
```yaml
{
    "cmd": "click",
    "target": {
        "x": 0, 
        "y": 0,
    },
}
```
* **x**: _integer_ - value of x coordinate
* **y**: _integer_ - value of y coordinate

## Server messages
### Field
Sends to create new game or restart current one
```yaml
{
    "cmd": "field",
    "num_x": 3,
    "num_y": 5,
    "field": {
        "hexes": [{
            "x": 0, 
            "y": 0, 
        }, {
            "x": 1,
            "y": 0,
            "unit": {
                "player": 1,
                "hp": 10,
                "damage": [2, 5],
                "speed": 3,
            },
        }, {
            "x": 0, 
            "y": 1,
            "content": "wall",
        },
        ...
        ]
    }
}
```
* **cmd**: _string_ - always "field" for this message
* **num_x**: _integer_ - field's width
* **num_y**: _integer_ - field's height
* **field**: _array[[Hex](https://github.com/Miol-Mor/battle-game/wiki/Web-socket-messages#hex)]_ - array of hexes that are located on the field

### Selecting
Sends when unit should be selected
```yaml
{
    "cmd": "selecting",
    "target": {
        "x": 0,
        "y": 0,
    },
    "highlight_hexes": [{
        "x": 0,
        "y": 1,
    }, {
        "x": 1,
        "y": 0,
    }],
}
```
* **cmd**: _string_ - always "selecting" for this message
* **target**: _[Point](https://github.com/Miol-Mor/battle-game/wiki/Web-socket-messages#point)_ - coordinates of hex where unit should be selected
* **highlight_hexes**: _array[[Point](https://github.com/Miol-Mor/battle-game/wiki/Web-socket-messages#point)]_ - coordinates of hexes that should be highlighted

### Deselecting
Sends when unit selection should be canceled
```yaml
{
    "cmd": "deselecting",
    "target": {
        "x": 0,
        "y": 0,
    },
}
```
* **cmd**: _string_ - always "deselecting" for this message
* **target**: _[Point](https://github.com/Miol-Mor/battle-game/wiki/Web-socket-messages#point)_ - coordinates of hex where unit should be deselected

### Moving
Sends when unit should be moved
```yaml
{
    "cmd": "moving",
    "coords": [{
        "x": 0,
        "y": 0,
    }, {
        "x": 1,
        "y": 2,
    }]
}
```
* **cmd**: _string_ - always "moving" for this message
* **coords**: _array[[Point](https://github.com/Miol-Mor/battle-game/wiki/Web-socket-messages#point)]_ - pair of points from which and to which unit should be moved

### Attacking
Sends when unit have been attack
```yaml
{
    "cmd": "attacking",
    "from": {
        "x": 0,
        "y": 0,
    },
    "to": {
        "x": 1,
        "y": 0,
    },
    "changes": {
        "hurt": [],
        "die": [],
    }
}
```
* **cmd**: _string_ - always "attacking" for this message
* **from**: _[Point](https://github.com/Miol-Mor/battle-game/wiki/Web-socket-messages#point)_ - coordinates of unit that attacking
* **to**: _[Point](https://github.com/Miol-Mor/battle-game/wiki/Web-socket-messages#point)_ - coordinates of unit that has been attacked
* **changes**: _[Changes](https://github.com/Miol-Mor/battle-game/wiki/Web-socket-messages#changes)_ - two arrays with hexes where units have been died and hurt

### State
Sends when game state have been changed for the player and after error
```yaml
{
    "cmd": "state",
    "state": "attack",
}
```
* **cmd*:* _string_ - always "state" for this message
* **state**: _string_ - current game state for player. One of _wait_, _select_, _action_, or _attack_

### Error
Sends when erroe have been occured 
```yaml
{
    "cmd": "error",
    "message": "GFY",
}
```
* **cmd**: _string_ - always "error" for this message
* **message**: _string_ - information about error

## Complex types
### Point
```yaml
{
    "x": 0,
    "y": 0,
}
```
* **x** _integer_ - coordinate x
* **y** _integer_ - coordinate y

### Unit
```yaml
{
    "player": 1,
    "hp": 10,
    "damage": [2, 5],
    "speed": 3,
}
```
* **player**: _integer_ - player's number
* **hp**: _integer_ - unit's health points
* **damage**: _[integer, integer]_ - array with two values: minimal and maximum damage, that unit may cause
* **speed**: _integer_ - number of hexes that unit can pass during movement phase

### Hex
```yaml
{
    "x": 0,
    "y": 0,
    "unit": {
        "player": 1,
        "hp": 10,
        "damage": [2, 5],
        "speed": 3,
    },
    "content": "wall",
}
```
* **x**: _integer_ - value of hex's x coordinate
* **y**: _integer_ - value of hex's y coordinate
* **unit**: _[Unit](https://github.com/Miol-Mor/battle-game/wiki/Web-socket-messages#unit)_ **optional** - unit located in hex
* **content**: _string_ **optional** - name of content located in hex

### Changes
```yaml
{
    "hurt": [{
        "x": 0,
        "y": 0,
        "unit": {
            "player": 1,
            "hp": 6,
            "damage": [2, 5],
            "speed": 3,
        },
    }],
    "die": [{
        "x": 0,
        "y": 1,
    }],
}
```
* **hurt**: _array[[Hex](https://github.com/Miol-Mor/battle-game/wiki/Web-socket-messages#hex)]_ - array of hexes where units have been hurt
* **die**: _array[[Hex](https://github.com/Miol-Mor/battle-game/wiki/Web-socket-messages#hex)]_ - array of hexes where units have been died 

***
# OLD STUFF

Units params are needed on a client to show them to player.  
#### Examples of messages:  
{"cmd": "turn"}  
{"cmd": "field", "row_n": 6, "col_n": 8, "hexs" : [...], "state": "attack"}

* **P** - Player
* **S** - Server

```yaml
{
   "this-json": "looks awesome..."
}
```

| Command    | Dir.   | Message                                   | Comment |
| ---------- | ------ | ----------------------------------------- | -------------------
| login      | P → S  | {}                   | I want to play |
| field      | S → P  | {<br>  "cmd": "field",<br> "state": "wait",<br> "row_n": 6,<br>  "col_n": 8,<br>  "hexes": [<br>    { "y": 0, "x": 0 },<br>    { "y": 0, "x": 1, "unit": { "player": 1, "hp": 10, "damage": [2, 5], "speed": 3 } },<br>    { "y": 1, "x": 0, "content": { "type": "wall" } },<br>    ... <br>  ] <br>}     | P1 - left player, P2 - right player |
| turn       | S → P  | {<br> "cmd": "turn", "state": "select" <br>}  | Your turn, bro |
| select     | P → S  | {<br> "cmd": "select", "target": {"y": 0, "x": 1} <br>}
| selecting  | S → P  | {<br> "cmd": "selecting",<br> "target": {"x": 0, "y": 0},<br> "highlight_hexes": [{"y": 1, "x": 1}, {"y": 1, "x": 2}],<br> "state": "action" <br>}
| action     | P → S  | {<br> "cmd": "action",<br> "from": {"y": 0, "x": 0},<br> "to": {"y": 1, "x": 2} <br>}       | from_y, from_x, to_y, to_x |
| moving     | S → P  | {<br> "cmd": "moving", "coords": [<br> {"y": 0, "x": 0},<br> {"y": 0, "x": 1},<br> {"y": 0, "x": 2},<br> {"y": 1, "x": 2}, <br>], "state": "attack"<br>} <br> | |
| attacking  | S → P  | {<br> "cmd": "attacking", "coords": {<br> "from": {"y": 0, "x": 0},<br> "to": {"y": 1, "x": 2} },<br> "changes": {<br> "hurt": [Hex1, Hex2...],<br> "die": [Hex3], <br>"state": "wait" <br>} }      | Changes after turn to redraw |
| error      | S → P  | {<br> "cmd": "error", "message": "move", "state": "action"} <br> or <br> {<br> "cmd": "error", "message": "attack", "state": "wait"} | Error types |
| end        | S → P  | {}                                       | End of game |

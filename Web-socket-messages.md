All messages are in [JSON](https://www.json.org/json-en.html) format

*** 

Table of contents
* [Client messages](https://github.com/Miol-Mor/battle-game/wiki/Web-socket-messages#client-messages)
    * [Click](https://github.com/Miol-Mor/battle-game/wiki/Web-socket-messages#click)
    * [Skip turn](https://github.com/Miol-Mor/battle-game/wiki/Web-socket-messages#skip)
* [Server messages](https://github.com/Miol-Mor/battle-game/wiki/Web-socket-messages#server-messages)
    * [Field](https://github.com/Miol-Mor/battle-game/wiki/Web-socket-messages#field)
    * [Selecting](https://github.com/Miol-Mor/battle-game/wiki/Web-socket-messages#selecting)
    * [Deselecting](https://github.com/Miol-Mor/battle-game/wiki/Web-socket-messages#deselecting)
    * [Moving](https://github.com/Miol-Mor/battle-game/wiki/Web-socket-messages#moving)
    * [Attacking](https://github.com/Miol-Mor/battle-game/wiki/Web-socket-messages#attacking)
    * [State](https://github.com/Miol-Mor/battle-game/wiki/Web-socket-messages#state)
    * [Queue](https://github.com/Miol-Mor/battle-game/wiki/Web-socket-messages#queue)
    * [End](https://github.com/Miol-Mor/battle-game/wiki/Web-socket-messages#end)
    * [Error](https://github.com/Miol-Mor/battle-game/wiki/Web-socket-messages#error)
* [Complex types](https://github.com/Miol-Mor/battle-game/wiki/Web-socket-messages#complex-types)
    * [Point](https://github.com/Miol-Mor/battle-game/wiki/Web-socket-messages#point)
    * [Hex](https://github.com/Miol-Mor/battle-game/wiki/Web-socket-messages#hex)
    * [Changes](https://github.com/Miol-Mor/battle-game/wiki/Web-socket-messages#changes)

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

### Skip
Pass turn to the next player
```yaml
{
    "cmd": "skip_turn",
}
```

## Server messages
### Queue
Sends when client is connected
```yaml
{
    "cmd": "queue",
    "players_number": 4,
    "your_number": 3
}
```
* **cmd**: _string_ - always "queue" for this message
* **players_number**: _integer_ - total number of clients connected to the server
* **your_number**: _integer_ - number of current client in queue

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
Sends when unit have been attacked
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
* **cmd**: _string_ - always "state" for this message
* **state**: _string_ - current game state for player. One of _wait_, _select_, _action_, or _attack_

### Queue
Sends when players connect/disconnect from the game to track there position in queue
```yaml
{
    "cmd": "queue",
    "players_number": 5,
    "your_number": 3,
}
```
* **cmd**: _string_ - always "queue" for this message
* **players_number**: _int_ - how many players connected to the game
* **your_number**: _int_ - your position in players queue. Can not be more than players_number

### End
Sends when game ends
```yaml
{
    "cmd": "end",
    "you_win": true,
}
```
* **cmd**: _string_ - always "end" for this message
* **you_win**: _boolean_ - true if you win, false if not

### Error
Sends when error have been occurred 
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

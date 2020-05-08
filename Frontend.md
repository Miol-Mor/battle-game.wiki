We use PixiJS library for operations with graphics.

# Why PixiJS
Will write later

# How to run
1. You need server, launched from the frontend directory.  
The simplest way is to use python.  
In terminal go to frontend directory:  
```cd .../battle-game/frontend```  
Run server using python 3:  
```python -m http.server 8000```

1. In browser go to http://localhost:8000/

# How to test
There are no tests yet.

# API
This code creates grid object and puts it to the page.
See this object in console:  
```grid```

Fill hex in row **y** and column **x**:  
```grid.fill_hex(y, x)```

Set parameters of grid in code:  
**script.js**  
```grid = new Hex_grid(app.stage, 8, 6, 50, 100, 100);```  

## Hex_grid class
Parameters:
* stage - where to draw grid (PIXI.Container)
* m, n - number of rows and columns in grid
* cellsize - length of side of a hexcell 
* x_offset, y_offset - left and top offsets inside stage
* cells - matrix of cells (call - cells[y][x]), numeration from the top left cell

Constants:
* BORDER_COLOR
* BORDER_WIDTH
* FILL_COLOR

Methods:
* draw - create cells array and draw grid on the stage
* fill_hex - fill hex in row y, column x with FILLCOLOR
* create_hex - create and return hex object with side = r

hex_obj:
* hex - PIXI.Graphics object
* points - array of its vertexes (needed to fill)
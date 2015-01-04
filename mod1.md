# Module 1 : merge maps

- [Description](mod1#Description)
- [Parameters](mod1#Parameters)
- [Return](mod1#Return)
- [Detail](mod1#Detail)

## Description
This module allow user to create a raster map that contains categories of land cover, categories of road and barriers. The module will merge the maps provided in selected order.


## Usage
1. In map manager, add maps: _land cover_ (raster), _road_ (vector), _barrier_ (vector) 
2. In module 1, for each maps, define the table of categories and add maps to _stack_
3. In _stack_ move the 


## Parameters


## Return
`merged__<tags>`

## Detail
This module use only raster maps with the same resolutions and coordinate reference system, proceeded by the _add to stack_ process described below. This step will populate the *stack*, which is a set of raster map formatted to contains defined distinct categories. The logic of this module relies on the fact that the order of the merging procedure impacts directly the accessibility analysis. A raster cell can contain only one category, even if in reality multiple category are present in the surface covered by the cell. This module let you select in such case which category should be prioritised over another. In other word, depending of which scenario the user want to produce, the position of roads in the stack (e.g. path under highways; preference given on pedestrian path) or the position of barrier (e.g rivers under a bridge, flooded area over roads) will produce a potentially different reality of travelling time.

### Example
We want to merge three maps : Lake, Highways and Track. The selected stack order will define the final merged map. In the figure below, we can observe that 4 different stack order will create 4 distinct scenarios:
1. Track > Highway > Lake : priority given on travel on track.
2. Highway > Track > Lake : priority given on travel on highways.
3. Track > Lake > Highway : Flood event. 
4. Lake > Highways > Track : Flood event, with priority given on highways.
 
![](https://raw.githubusercontent.com/wiki/fxi/accessModShiny/img/mod1_stack_order.png)




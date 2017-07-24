# Module 1 : merge maps

- [Description](#description)
- [Parameters](#parameters)
- [Return](#return)
- [Detail](#detail)

## Description
This module allow user to create a raster map that contains categories of land cover, categories of road and barriers. The module will merge the maps provided in selected order.


## Usage
1. In map manager, add maps: _land cover_ (raster), _road_ (vector), _barrier_ (vector) 
2. In module 1, for each maps, define the table of categories and add maps to _stack_
3. In _stack_ move maps in selected order (see [detail](#detail))
4. Add at least one tag and proceed to merging maps process.


## Parameters
1. Landcover: a table of categories and corresponding labels. Edition can be done from the UI
[[img/mod1_lcv.png]]
2. Road : a table of distinct combinasion from a category column and a label column. Selection is done with a drop down menu.
[[img/mod1_stack.png]]
3. Barrier : selection on the type of geometry to import as a barrier: point; line; area. 
[[img/mod1_barrier.png]]
4. Merge
[[img/mod1_stack_merge.png]]


## Return
`merged__<tags>`

## Detail
This module use only raster maps with the same resolutions and coordinate reference system, proceeded by the _add to stack_ process described below. This step will populate the *stack*, which is a set of raster map formatted to contains defined distinct categories. The logic of this module relies on the fact that the order of the merging procedure impacts directly the accessibility analysis. A raster cell can contain only one category, even if in reality multiple category are present in the surface covered by the cell. This module let you select in such case which category should be prioritised over another. In other word, depending of which scenario the user want to produce, the position of roads in the stack (e.g. path under highways; preference given on pedestrian path) or the position of barrier (e.g rivers under a bridge, flooded area over roads) will produce a potentially different reality of travelling time.

### Add to stack process
- Land cover. After the map has been selected, the original category are extracted and displayed in a table. After editing this table, when _add to stack_ is called, the new category table is linked to the provided map and a copy is made to be displayed in stack list.
- Road. After the map selection, a function search for an integer and a character column in the attribute table and display the results in menu. When the choice of category and value columns are set, the distinct combinasion are shown in a table. When the resulting table is correct, the _add to stack_ process will look on each category and extract a subset of geometry to be rasterized and added to the stack.
- Barrier. After the map selection, a table will show a summary of geometry feature. The user can then select area, line or point geometry to be rasterized. After this choice, the _add to stack_ process will create, a raster layer. This stack layer will not contain any category and will be used as a inverse mask for the raster merging.

### Ordering and merging process
Once selected maps are added to the stack, the layer ordering can be done. During the merging process, the non-null cells from first layer on top will be added to the resulting merged map. The following layers will fill any NULL value given by the precedent layers. The barrier layers act as inverse masks for the next maps below them: value are then added only if they match an available cell and if they match a cell not covered by the barrier.

## Example

* Illustration of merging logic

top layer

1 1 1 1   
1 0 0 1   
1 2 3 0   
0 0 0 0   

barrier layer

1 0 0 0   
0 1 0 0   
0 0 1 0    
0 0 1 0   

bottom layer

3 4 5 7   
8 9 9 7   
3 4 8 7   
8 7 6 5   

Result merged

1 1 1 1   
1 0 9 1   
1 0 3 1   
8 7 0 5   

* Illustration of different stack order selection
We want to merge three maps : Lake, Highways and Track. The selected stack order will define the final merged map. In the figure below, we can observe that 4 different stack order will create 4 distinct scenarios:

    * 1 Track > Highway > Lake : priority given on travel on track.
    * 2 Highway > Track > Lake : priority given on travel on highways.
    * 3 Track > Lake > Highway : Flood event. 
    * 4 Lake > Highways > Track : Flood event, with priority given on highways.
 
[[img/mod1_stack_order.png|align=center]]
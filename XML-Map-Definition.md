XML Schema (as required for the map editor).  Not all tags maybe required in the actual Java implementation or perhaps others will need to be added.

**Map Details (map_details):**
* name
* date
* description
* author

**Map Specification (map_specs)**
* height
* width
* tile_size_height
* tile_size_width

**Grid (grid) => consisting of Tiles (tile)**

**Tile**
* x
* y
* type
* direction

N.B. see example 5x5 map file uploaded in editor src
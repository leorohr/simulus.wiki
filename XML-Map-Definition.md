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

comment: grid should be a square i.e. X x Y where x=y.  Also tile sizes should be a multiple of height & width of the map.

**Grid (grid) => consisting of Tiles (tile)**

**Tile**
* x {00-99}
* y {00-99}
* type {land, lane, intersection}
* direction {north, south, east, west}

N.B. see example 5x5 map file uploaded in editor src
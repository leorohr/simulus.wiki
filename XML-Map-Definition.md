XML Schema.  Not all tags maybe required in the actual Java implementation or perhaps others will need to be added.

**Map Details (map_details):**
* name
* date
* description
* author

**Map Specification (map_specs)**
* canvas_szie
* number_of_tiles

comment: grid should be a square i.e. X x Y where x=y.  Also tile sizes should be a multiple of height & width of the map.

**Grid (grid) => consisting of Tiles (tile)**

**Tile**
* x {00-99}
* y {00-99}
* type {land, lane, intersection}
* subType {grass, dirt, city}
* direction {north, south, east, west}
* laneNo {0, 1, 2, 3}
* isBlock {true, false}

Example land:
      <x>08</x>
      <y>00</y>
      <type>land</type>
      <subType>CITY</subType>
      <direction/>
      <laneNo/>
      <isBlock/>

Example lane:
      <x>00</x>
      <y>00</y>
      <type>lane</type>
      <subType/>
      <direction>EAST</direction>
      <laneNo>0</laneNo>
      <isBlock>true</isBlock>


### embedded iframe

| component  | payload  |  notes |  
|---|---|---|
| **Core payload**  | 5.2 kb  | *only html*  | 
| **Initial mapview (avg)**  | ~1Mb  | *It may vary depending on the map complexity or if the map has baselayer or torque layer and map size*  |  
| **Initial mapview (mobile size)** |  ~150kb  |   |  
| **Initial mapview (30" monitor)** |  ~1.2Mb  |   |

Payload for i: ~1Mb, It may vary depending on the map complexity or if the map has baselayer or torque layer and map size.
For a small map (mobile size): ~150kb of tiles
For big map (30" monitor): ~1.2Mb of tiles 

So basically, to see a map:
5.2kb html + 153kb cartodb.js + 13kb carto.css + 20kb*number_of_tiles

Payload for initial interactivity layer: initial_mapview_payload + 2kb (grids are loaded on demand)

### cartodb.js 

Payload for full cartodb.js: 153kb

Payload for cartodb.core.js: 17kb (core library is not enough to show a map, you would need another 33 + 2.4 kb from leaflet to see a map)

Payload for cartodb.css: 13kb

##### developer files

Payload for cartodb.uncompressed.js: 244Kb


INTRODUCTION
============

CartoDB uses a number of custom [PLpgSQL](http://www.postgresql.org/docs/8.3/static/plpgsql.html) functions to perform a few magical things. Those functions are accessible to users on CartoDB as well, so we would like to document what they are and what they do here.

### Spatial functions

### Tile functions

[CDB_XYZ_Extent](CDB_XYZ_Extent) - Find the extent of a tile by XYZ

[CDB_XYZ_Resolution](CDB_XYZ_Resolution) - Find the pixel resolution of tiles

### Statistical functions
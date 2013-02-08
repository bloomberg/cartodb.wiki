Determine the spatial extent of a tile based on the tile's XYZ coordinate.

#### Example

```sql
SELECT CDB_XYZ_Extent(0,0,0)
--- Returns a WKB polygon in Webmercator (SRID 3857)
```

#### Arguements

* **x**
* **y**
* **z**
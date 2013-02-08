Return pixel resolution of tiles at a given zoom level

#### Using the function

Take a common tile with coordinates x=3, y=2, z=2,

![2/3/2](https://viz2.cartodb.com/tiles/quantile_breaks/2/3/2.png)

To determine the resolution of these pixesl,

```sql
SELECT CDB_XYZ_Resolution(2)
--- Returns a float, 39135.7587890625
```

#### Arguements

CDB_XYZ_Extent(x)

* **x** integer
On [raster import](https://github.com/CartoDB/cartodb/wiki/PostGIS-Rasters-Support#importer-support),
rasters need to be projected to webmercator first (srs=epsg:3857).
Then they need to be scaled to the closest scale of the webmercator grid, preferring an higher scale over a lower scale.

- Start from the scale of the raster, example:

  `` input_scale=`gdalinfo HYP_HR-wm.tif | grep '^Pixel Size' | sed 's/.*(\([^,]*\).*/\1/'` ``

- Divide the resolution of tiles in zoom 0 of webmercator grid (z0=156543.03515625) by the input scale

  `` factor=`echo "scale=10; $z0/$input_scale" | bc` ``

- Find the closest power of 2 to the factor (on the lower bound)

  `` pow2=`echo "pw=l($factor)/l(2); scale=0; pw/1" | bc -l` ``

- Elevate the factor to the found closer power of 2:

  `` out_scale=`echo "scale=10; $z0/(2^$pow2)"| bc` ``

- To be sure the final scale is not (for appriximation reasons) higher than the official grid value, it can be reduced by a 0.01% of its value:

  `` out_scale=`echo "scale=10; $out_scale-($out_scale*0.0001)" | bc` ``

Now that the output scale has been computed, we use gdalwarp to downscale the raster:

```gdalwarp -tr $out_scale -$out_scale HYP_HR-wm.tif HYP_HR-wm-al.tif```

The output raster should then have a pixel scale which is 0.01% lower than the one for zoom level = $pow2.
The percentage of reduction could be reduced, or even omitted, after verifying that the scale does not become slightly higher than the target (on this reguard we could maybe allow the mapnik pgraster plugin to use a tolerance when looking for appropriate overviews, to avoid picking the higher resolution level for a small difference).

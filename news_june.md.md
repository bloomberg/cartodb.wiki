
# CartoDB June

CartoDB core team (and people outside CartoDB!) does a lot of things (sometimes too many at the same time) and most of them don't get
enough attention. That's a pitty since some of them are really useful, I collected some of the most important/interesting for you.

## Previews for every map 
Each map in cartodb has an associated [named map](http://docs.cartodb.com/tutorials/named_maps.html) in Maps API, that's the way cartodb.js
renders tiles for a visualization. Maps API had support to blend http layers with data form the user
database but we were not using it, we were only creating the named map with user layers (mapnik and
torque ones).

With this improvement base layers are being added to the named map so you can have nice previews of
your visualizations, for example a preview for [this map](https://team.cartodb.com/u/javi/viz/7a99951e-aba7-11e3-b843-0e10bcd91c2b/public_map):

![map](https://javi.cartodb.com/api/v1/map/static/named/tpl_7a99951e_aba7_11e3_b843_0e10bcd91c2b/400/400.png)

We are working for providing [nicer urls](https://github.com/CartoDB/cartodb/issues/4153) for this.
You can also check the [development ticket](https://github.com/CartoDB/cartodb/issues/3879) if you are curious

## Cartodb.js 3.15
As I said before Maps API has the possibility of blending layers so we added support for this in
cartodb.js:

```
cartodb.createLayer(map, {
  user_name: 'examples',
  type: 'cartodb',
  sublayers: [
    {
      type: "http",
      urlTemplate: "http://{s}.basemaps.cartocdn.com/dark_nolabels/{z}/{x}/{y}.png",
      subdomains: [ "a", "b", "c" ]
    },
    {
       sql: 'select * from country_boundaries',
       cartocss: '#layer { polygon-fill: #F00; polygon-opacity: 0.3; line-color: #F00; }'
    }
  ]
}).addTo(map)
```

[check full example](https://github.com/CartoDB/cartodb.js/blob/develop/examples/leaflet_sandwich.html)

## Two more basemaps with only labels

urls:

```
http://{s}.basemaps.cartocdn.com/light_only_labels/{z}/{x}/{y}.png)
http://{s}.basemaps.cartocdn.com/dark_only_labels/{z}/{x}/{y}.png)
```

![L](http://a.basemaps.cartocdn.com/light_only_labels/0/0/0.png)
![D](http://a.basemaps.cartocdn.com/dark_only_labels/0/0/0.png)


## GDAL 2.0 released 

This version contains a lot of improvements in CartoDB driver, check the [CartoDB GDAL driver](http://www.gdal.org/drv_cartodb.html) and the [blog post](http://blog.cartodb.com/data-sync-ogr/) with some example usages. Some other things are being included in 2.1 to improve CSV loading, will talk about this next time.


## Import API support in cartodb python client
[Python client for CartoDB](https://github.com/cartodb/cartodb-python#usage-example-import-api) was able to fetch data form our SQL API, with this addiction you can also
upload files to CartoDB, as easy as:

```
cl = CartoDBAPIKey(API_KEY, cartodb_domain)
fi = FileImport("test.csv", cl)
fi.run()
```

Check the [full example](https://github.com/cartodb/cartodb-python#usage-example-import-api)

## File uploader CLI
Instead of having to login to login in CartoDB and drag a file you can just import using command
line. Kudos to [Calvin from App Geo](https://github.com/calvinmetcalf)

https://www.npmjs.com/package/cartodb-uploader

## Improvements in postgis mapnik plugin

CartoDB renders tiles using mapnik and we use extensively the postgis plugin. We are adding some
improvements in order to speedup the rendering using the new features we added to PostGIS 2.2.
Basically we are improving transfer sizes removing not needed points (with snaptogrid and clip2box)
and reducing the payload with TWKB. More about this comming, here is the [development branch](https://github.com/cartodb/mapnik/tree/2.3.x.twkb)

We will rollout this improvement little by little to user accounts.

## Postgres FDW

Default postgres FDW does not allow to pass spatial filters between postgres instances, that's a
pretty big issue for us since if you are fetching data to render a single tile with the following
SQL:

```
select * from remote_table where the_geom_webmercator && TILE_BBOX
```

postgres will fetch the whole ``remote_table`` and will run the spatial filter in local. If the
table has 10Mb records the problem becomes really important.

Paul has been working on a version of that FDW where postgis filters and sent between instances,
check the [branch in github](https://github.com/pramsey/postgres/tree/9.4-postgres-fdw-postgis)
FDW postgres
https://github.com/CartoDB/cartodb/issues/3879

## MVT tests

We did some tests with mapbox vector tiles rendering from Maps API. We managed to show some polygons
with [tangran](https://mapzen.com/blog/tangram-a-mapping-library) and [mabboxgl](https://www.mapbox.com/mapbox-gl/). The development branch is [here](https://github.com/CartoDB/Windshaft/tree/mapnik-mvt).

Here is the proof we managed to rendering some spanish administrative regions :_)

![mvt rendering](https://lh3.googleusercontent.com/elLK_KmtVyRHOqjWkA9uatemPYYLB3ckjQAQQxLt4n0=w888-h1183-no)




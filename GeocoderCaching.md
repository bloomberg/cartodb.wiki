When using geocoders with CartoDB most of the time there is an associated cost on performing those geocodes. This makes it hard for testing and invalidate cases when you have to recreate multiple times the same table and it is not a good idea to geocode again what was geocoded before.

Therefore we propose a Geocoder caching service. It will be used by any service that makes calls to external geocoder. The idea is to use a CartoDB database directly so it is managed with the rest of the infrastructure.

## Database definition

The GeocodingCache CartoDB database will have the following table:

geocodes(cartodb_id::serial,the_geom::geometry,geocode_string::text,used::integer)

This table will store all geocoding rows being sent to the service, so it can grow to millions.

We will have the following index:

geocode_hash_idx on md5(geocode_string)

## Queries

For example imagine on the geocoder db has:

1,(10 10), 'Eloy Gonzalo 27,Madrid,Spain'
2,(120 -60), '148 Lafayette St. NY'


### Look for existing records

`WITH addresses(address) AS (`
  `'Eloy Gonzalo 27,Madrid,Spain',`
  `'148 Lafayette St. NY'`
`),`
`upsert AS (`
   `INSERT INTO geocodes(address,used) VALUES(addresses.address,1)`
`)`

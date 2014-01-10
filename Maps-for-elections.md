Page defining the structure of the new landing page dedicated to election maps where we explain the real-time capabilities and we publish some tutorials related with this

## Past examples 

- [Senate Map NYT 2010](http://elections.nytimes.com/2010/results/senate)  
- [Presidential elections Map NYT 2012](http://elections.nytimes.com/2012/results/president)  
Cool visualizations specialy the Size of lead and the changes in results map
- [CNN Electoral Map] (http://edition.cnn.com/ELECTION/2012/ecalculator#?2008results)
- [Elections 2012 Huffington Post](http://elections.huffingtonpost.com/2012/romney-vs-obama-electoral-map)  
Cool splitting by state in the distribution bar
- [USA Today Elections Map](http://i.usatoday.net/news/graphics/elections-2012-app/index.html#map/president)


## Description of real-time maps

Media coverage for elections is huge, and basically there are two different moments where people got interested about the results with different requirements; When the votes are being counted - where people wants to see how the results are appearing/changing- and after the results are official - where people is willing to spend some time analyzing the results.

For the first of these moments, real-time maps are a must. We need maps that get refreshed each XX seconds/minutes to display the latest results. Another interesting thing to visualize during the counting stage is the changes on trends.

## Templates

I'm almost inclined to recommend that we have at least two templates here, one tile and one vector. The reason that the tile version could be sweet is that we could expose some of the CartoDB zoom based simplification methods while reducing the number of map views they have to worry about (real-time maps with any refresh could eat map-views if tile based...)

Apart from the technology side, a thing that is very common in election maps is the possibility to compare the actual results with the latest elections. This could be done by showing two maps at the same time or creating an 'swipe to compare' map [like this](https://www.mapbox.com/blog/swipe-layers/).

The most common way to visualize this data is by creating choropleth maps showing the distribution of winner parties or bubble maps which also can show the how big is the difference between the winner and the second one (Size of lead).

Another thing that is very common is a way to visualize the seats distribution for each political party.

Ideally for creating a new Election map, an user would only have to create tables with the specified model (we can generate some SHP with fake data to make easier for them to get started) and configure some easy options on a config file.


## Features

Key features and a rundown of configurable parameters in our templates (things like, refresh rate, color scheme, etc.)

## Data model
* Candidate_X_name [string]
* Candidate_X_votes [number]
* Candidate_X_party [string]
* Candidate_X_party_color [string]
* Adm_region [geometry]
* Adm_region_attribute(s) (imagine GDP, unemployment rate, etc...) [number]


## Documentation

obv...
# intro

Current infowindow API has done its work but many users are asking for more, this document summarize all those feature requests from users

# feature requests

 - open/close infowindow from javascript api (and be able to listen those events). https://gist.github.com/javisantana/7b817fda1e7511c451c7
 - change data provider for infowindow. For example many users want to show data from a custom sql based on cartodb_id and other stuff. https://gist.github.com/javisantana/6451830
 - change infowindow size inside CartoDB. Currently this can be done using cartodb.js using a hack (so a api endpoint should be provided for that): https://gist.github.com/javisantana/6696187
 - show custom content: https://gist.github.com/javisantana/7690143
 - DOMready events to do things after infowindow it's rendered
 - extend template formatting options (to format numbers and so on)
 - create infowindows form scratch (without need a viz.json)
 - manage layer order interaction properly

# reference
 - gmaps infowindow api: https://developers.google.com/maps/documentation/javascript/reference?hl=es#InfoWindow
 - leaflet popup api: http://leafletjs.com/reference.html#popup
## Intro

Current Infowindow API has been very good so far, but users are asking for more. Let's see can we can improve that! :smile: 

## What we have today

Right now, it's possible to work and customize infowindows via `sublayer.infowindow`. This is a Backbone.Model with the following attributes: `template`, `sanitizeTemplate`, `width`, 
`maxHeight` (more info [here](http://docs.cartodb.com/cartodb-platform/cartodb-js.html#sublayerinfowindow)).

We can do things like:

```
  ...
  sublayer.infowindow.set({
    template: $('#infowindow_template').html(),
    width: 218,
    maxHeight: 100
  });
  ...
```

## What users are asking for

 - create infowindows form scratch (without the need of a viz.json).
 - open/close infowindow from javascript api (and be able to listen those events). [example](https://gist.github.com/javisantana/7b817fda1e7511c451c7).
 - DOMready events to do things after infowindow it's rendered.
 - change data provider for infowindow. For example many users want to show data from a custom sql based on cartodb_id and other stuff. [example](https://gist.github.com/javisantana/6451830).
 - show custom content: [example](https://gist.github.com/javisantana/7690143).
 - extend template formatting options (to format numbers and so on).
 - manage layer order interaction properly.
 - change infowindow size inside CartoDB. Currently this can be done using cartodb.js using a hack (so a api endpoint should be provided for that): [example](https://gist.github.com/javisantana/6696187).

# Other APIs for infowindows/popups:
 - [GMaps InfoWindow API](https://developers.google.com/maps/documentation/javascript/reference?hl=es#InfoWindow).
 - [Leaflet Popup API](http://leafletjs.com/reference.html#popup). 
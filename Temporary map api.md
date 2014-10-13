## intro

temporally map api would allow to "given an url with data or provide the data + a visualization template generate a map".

An example of this would be:
- a third party with Tb of information generates a CSV report
- they call this api and a embed url is returned
- they include that embed url with the map in their application

## technical approach

there is no clear decisions about this, the ideas were:

- use the current import API so with the data + a visualization ID we will generate that
- in the editor there would be a new section with the templates that can be used

## tasks

- decide where that api belongs: platform or editor. I'd say it belongs to platform so we use the importer + maps api for that
- see what constrains we put on the CSV/whatever format we use for this
- analyze how to create a template from a visualization 
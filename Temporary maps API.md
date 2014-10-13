## Intro

Temporary maps API would allow to "given an url with data or provide the data + a visualization template generate a map".

An example of this would be:  
1. A third party with Tb of information generates a CSV report  
2. They call this api and a embed url is returned  
3. They include that embed url with the map in their application

## Technical approach

There is no clear decisions about this, the ideas were:

- Use the current import API so with the data + a visualization ID we will generate that.
- In the editor there would be a new section with the templates that can be used.

## tasks

- Decide where that api belongs: platform or editor. I'd say it belongs to platform so we use the importer + maps api for that
- See what constrains we put on the CSV/whatever format we use for this
- Analyze how to create a template from a visualization 
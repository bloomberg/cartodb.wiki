## Introduction

Fork visualizations feature allows any user to import a visualization in their account, including all the metadata and data (tables), and keeping the relation with the original visualization. For the v1 there will be no option to merge back visualizations, but we should not discard this for the future.

## technical implementation

- create a format for export/import visualizations: 
   - We evaluated OGC standard GeoPackage but it's pretty bloated and it's too big for our needs.
   - Should be focused on performance. One of the things we need is to be able to move form one account to another as fast as possible. One of the main problems will be the table data so we would try to use a format as close to postgres as possible (see COPY postgres help page)
   - the first package draft would include something like this (this need to be public documented):
       - viz.json: the file we use to export visualization metadata. Maybe we need to add something
       - assets/*: all the assets used in the visualization (markers, patterns)
       - tables/*: list of tables dump needed for the visualization, including the schema

- add API to import/export a visualization (public documented).
  - it should be able to use from the frontend

- UI for onboarding, these are a set of changes in the editor so when a tag is specified in the url we should show a list of visualizations related to the tag (for example, "finance"). When the user clicks on one of them we import and redirect

## other disucussion
We need to evaluate if the import/export belongs to platform or editor


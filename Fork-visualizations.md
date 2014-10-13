## Introduction

Fork visualizations feature allows any user to import a visualization in their account, including all the metadata and data (tables), and keeping the relationship with the original visualization, so in the future we can work on merge visualizations, visualize all the forks done and see the changes done on each of them, etc...

## Technical implementation

- Create a format for export/import visualizations: 
   - We evaluated OGC standard GeoPackage but it's pretty bloated and it's too big for our needs.
   - Should be focused on performance. One of the things we need is to be able to move form one account to another as fast as possible. One of the main problems will be the table data so we would try to use a format as close to postgresql as possible (see COPY postgresql help page)
   - The first package draft would include something like this (this need to be public documented):
       - viz.json: the file we use to export visualization metadata. Maybe we need to add something.
       - assets/*: all the assets used in the visualization (markers, patterns).
       - tables/*: list of tables dump needed for the visualization, including the schema.

- Add API to import/export a visualization (public documented).
  - It should be able to use from the CartoDB Editor.

- UI for onboarding, these are a set of changes in the editor so when a tag is specified in the url we should show a list of visualizations related to the tag (for example, "finance"). When the user clicks on one of them we import and redirect.

## other disucussion
We need to evaluate if the import/export belongs to platform or editor.
We need to define what relationship will be saved on the database in order to follow the entire life of a visualization / data.


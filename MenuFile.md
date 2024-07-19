The File menu contains actionable items for the setup of the current Cad Project.

## Create

The File Create Action triggers the cleanup of the current CAD Canvas, and the creation of a new CAD Project.

## Open

The File Open Action opens a file chooser dialog and triggers the loading of a CAD Project from the selected file. The CAD Canvas is configured with the width and height dimentions as defined in the selected file. The Project Categories are loaded from the selected file. The CAD Canvas is populated with the Shapes defined in the selected file, and the Shapes binding with the Categories is maintained.

## Save

The File Save Action opens a file chooser dialog and triggers the storing of the CAD Project to the selected file. If the file does not exist, then it will be created, if the file exists, the file will be replaced. The CAD Canvas dimensions, the Shapes, the Shapes binding with the Categories, and the Project Categories are stored in the selected file.

## Close

The File Close Action triggers the quit operation for the application. Any unsaved changes applied to the CAD canvas will be discarded.

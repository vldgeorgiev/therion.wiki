### XTherion
* December 2016
  * Russian translation updates by V. Suhachev
* November 2016
  * Added 4 more symbol scales to the existing 5 ones: 2XS < XS < S < M < L < XL < 2XL < 3XL < 4XL. Each is approximately 50% larger than the previous.

* Older
  * Keyboard shortcut to delete the selected line point - Ctrl+Shift+D
  * Keyboard shortcuts to zoom in and out - Ctrl+Up/Down
  * Colouring of several lines based on type: walls, pit, slope, border, etc
  * Colouring and triangular shape of station points
  * Line simplification command to reduce number of points in a line. Setting for smoothness in xtherion.ini

### Therion
* December 2016
  * The list KML and HTML exports use the filename as a title. A bit better language export in them too
  * Option to disable surface or splay shots in kml model "-disable surface-centerline"
  * Option "-enable/-disable entrances" in kml model and map exports. The parameter for "map" is new and only supports KML entrances so far.
  * Russian translation updates by V. Suhachev
* November 2016
  * Option to disable surface or splay shots in kml models.
  * Option "-enable/-disable entrances" in kml model and map exports. It is based on the existing option for model exports. The parameter for "map" is new and only supports KML entrances so far.
  * Updated elevation grid to show both depth and altitude of cave, instead of altitude only. Depth is in the left column, altitude in the right.
  * Added 4 more symbol scales to the existing 5 ones: 2XS < XS < S < M < L < XL < 2XL < 3XL < 4XL. Each is approximately 50% larger than the previous.

* Older
  * Updated .3d export to include coordinate system and and date-surveyed
  * Added basic CSV database export with survey legs, names and equate commands
  * Fix warning "Can't Open Cavern Log File For Input" with newer versions of Survex installed. Suggested by Olly Betts https://mailman.speleo.sk/pipermail/therion/2015-September/005604.html
  * Updated line rope, which was hidden by default; added option to show/hide anchors and rebelay loops with the "-anchors on/off" and "-rebelays on/off" options. Based on the already existing metapost code
  * Updated line handrail to use small squares instead of points to look a bit different from line rope
  * KML map/model exports with name (survey title) and description (length/depth) in the specified language
  * KML map/model include entrances with custom icons
  * KML model shows surveys and subsurveys with their names in a tree-like structure
  * KML model contains surface legs in a different subfolder and colour
  * KML map shows list if maps with their defined colours (if -layout option is used)
  * KML map contains the map-comment text (if -layout option is used)
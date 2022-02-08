<a name="325"></a>
## Build [[325]](https://github.com/xoxor4d/iw3xo-radiant/releases/tag/325)
### __[Effects]__
- add effects framework (from effectsEd)
- add __fx_origin__ entity via custom project and def file

#### _current functionality_
- load .efx files (effectsEd files)
- convert and display effects within radiant
- play, play-repeat, pause and stop effects
- adjust effect timescale 
- draw debug triangles for effect meshes

#### _current limitations_
- can not edit effects (like effectsEd)
- can not play multiple .efx's at once (multiple fx entities)
- physics are not supported
- decals (mark meshes) are not supported

#### _using effects_
- place an __fx_origin__ entity
- change the default effect by using the "open file dialog" button within entity properties (behind effect name)
- use camera toolbar or main toolbar buttons (later invisible by default) to start / stop / pause effects
- use the effects settings window to adjust timescale or toggle debug tris drawing

#### _createfx generator logic (menubar > file > generate file > createfx)_
- generate _createfx / loadfx_ files for all __fx_origin__ entities on the currently loaded map
- exports files to _bin/IW3xRadiant/createfx_

<br>

### __[Entity Properties]__
- __model__ keyvalue pair is now a droptarget (drag models from modelselector into the textbox)
- add "open file dialog" button behind __model__ keyvalue pair, replacing the delete button
- add "open file dialog" button behind __fx__ keyvalue pair
- add fx_origin logic

<br>

### __[General]__
- IW3xRadiant now creates and loads its own registry keys and no longer uses the stock ones 
- minimizing radiant and closing it from the taskbar will no longer result in an assert on the next startup
- fix unwanted guizmo transformations when selecting multiple brushes/entities (no guizmo activation till initial left click is released)
- fix an assertion when docking the edit colors window
- add play, repeat, pause, stop and effect settings to the camera toolbar
- add new/missing commands to the main toolbar (invisible by default)
- add new/missing commands to the hotkey list so that they can be bound
- merge fakesun/postfx and effects settings windows
- more visually pleasing tooltips (camera toolbar)
- make normal-based fake lighting the default
- rename menubar > file > _misc_ to _Generate File .._
<a name="411"></a>
## Build [[411]](https://github.com/xoxor4d/iw3xo-radiant/releases/tag/411)

### __[New Features]__
- entity info window - hovering over an entity in the list will highlight it using a bounding box
- integrated the layer window into the toolbox and made the context menu work on the hide and freeze buttons
- selection-tint will now be applied to selected light entities
- surface inspector: added a _'Use Original Logic'_ checkbox to toggle between new additive/subtractive - per surface - logic and the original surface inspector logic that uses settings of the first face and applies these onto all other selected surfaces/brushes.

##### added new createFX functionality
> - new kvp `fxloop`, `loop_wait` and `is_sound`  
> - kvp `fxloop` `1` lets createFX generation use loopfx instead of createOneshotEffect eg: `maps\mp\_fx::loopfx("effect_1", (304.00, -140.00, 104.00), 50);`  
with `loop_wait` specifying the timeout, 50 in this case.
> - enable loopsound generation via kvp `is_sound` `1` & define sound with kvp `soundalias` `name`

<br>

### __[Fixes]__
- fixed the 'flickering' outlines issue on selected objects that was occurring under certain conditions
- fixed update check (rapidjson related)
- limited amount of toast messages for very frequent error's
- classnames drawn on the grid used a color that was changing when using the windows color dialog (K) -> switched to a different saved color
- unbound default hotkey for the patch inspector (Shift + S)  
`OG radiant does not clear the PatchInspector hWnd pointer upon closing the window. The hWnd pointer is boolean checked in multiple functions (like BeginDrag or OnSelect) to run PatchInspector related code. This leads to error messages upon selections until radiant is restarted.`

##### surface inspector: 
> - texture scalar used for width/size no longer affects texture shifting
> - display correct shifting values (as orig. surface inspector) and inc/dec of 1 will no longer shift by a full texture width/height (made it seem like shifting was not working)

<br>

### __[Known Issues]__
- active effects / physx objects might look like they “sink” into nearby geometry (based on camera distance)
- effects in the effects browser will be culled based on radiant's camera position (only when BSP-view is active)

---

<br>

<a name="400"></a>
## Build [[400]](https://github.com/xoxor4d/iw3xo-radiant/releases/tag/400)

### __[New Features]__
- Mesh Painter (xmodels/prefabs) with per object settings, random size, angles, weight etc.
- Effect Browser with preview and drag & drop support
- Materials can now be reloaded (individually) without restarting radiant ( texture window context-menu)
- Guizmo can now be toggled between World & Local mode (camera toolbar or menubar > selection)
- Radiant now tracks the total time spent per map & prefab and displays it within the menubar and discord rpc
- Preview sky materials in the texture window
- Ability to create patches instead of brushes when dragging the left mouse button on the grid window (menubar > grid > new-patch-dragging)

### __[General]__
- map snapshots are now enabled by default (first ever use of radiant)
- filter window is now integrated into the toolbox (can be toggled off)
- added a “group” submenu to grid and camera context menus to quickly create, select and destroy brush groups (func_group / brushmodel)
- filedialog: added shortcuts to most used folders
- CreateFX generation now includes fx_origins found within prefabs
- entity properties: added select by kvp (drop-down menu next to kvp)
- vertex edit: add random alpha mode to noise generator
- the “invalid hwnd assert” now displays a hint that modtools might not be installed correctly

### __[d3dbsp]__
- added option to disable auto bsp-view after compilation is done
- added option to auto generate CreateFX files after compilation is done (will add files to suitable folders in **/raw/**)

### __[Bug Fixes]__
- guizmo: fixed various issues (activation / unwanted translations etc.)
- guizmo: gets disabled when holding either alt / ctrl or shift to not interfere with default radiant behaviour
- texture window: using 'show all' or 'all in use' disables favourite list
- model browser: fix preview for models using the flag shader
- effects editor: gui fixes (imgui ID collisions)
- fixed numpad enter key getting stuck
- disabled ability to compile bsp when inside a prefab
- preferences: clamp fov range to prevent values above 180 or below 0

---

<br>

<a name="377"></a>
## Build [[377]](https://github.com/xoxor4d/iw3xo-radiant/releases/tag/377)

### __[New Features]__
- in-radiant player movement (loosely based on cod4's movement) using physx for collision detection / handling
- movement can be enabled from the camera toolbar or by using the hotkey (F3 by default) and disabled by pressing ESC or dragging the right mouse button

### __[General]__
- added a searchbox / filter to the prefab browser
- slight fx-editor gui overhaul and fixes
- texture window overhaul (right-click context menu)
- changed default material from __$default__ to __caulk__
- pressing CTRL, ALT or SHIFT now hides the camera guizmo to not interfere with radiant functionalities (object placement, selecting vertices etc.)

### __[Bug Fixes]__
- fixed an issue with physx to misc_model conversion that created alot of brushes when using undo / redo
- fixed broken spotlight preview
- disable switching toolbox tabs with TAB when cursor is inside a textbox (KVP)
- fixed several issues in the entity preferences dialog that could result in poor performance
- fixed an issue that added origin/angles key-value pairs to the worldspawn entity
- debug drawings (debug lines / portal debugging etc) no longer show up in reflections generated when compiling bsp within radiant
- alot of fixes related to fx-editor curves (proper allocations and freeing)
- playing effects using the outdoor sampler no longer crash radiant

---

<br>

<a name="372"></a>
## Build [[372]](https://github.com/xoxor4d/iw3xo-radiant/releases/tag/372)

### __[New Features]__
- **Nvidia PhysX** integration with support for physics-enabled effect-models (can be turned into misc_models at any point) and dynamic prefabs

### __[General]__
- added tutorials for using PhysX
- pressing TAB while hovering the toolbox window now toggles between childs
- drag-drop support from model browser to fx-editor visuals
- invalid / non-material materials should no longer crash radiant upon loading
(`mtlRaw->info.sortKey .. MTL_SORT_PRIMARY_SORT_KEY_BITS .. not in [x, x]` assert)

### __[Bug Fixes]__
- fixed debug rendering (model names / portal debugging etc) causing an assert when generating reflections
- fixed a freeze that could occur on startup if a new release is available that has no downloadable content 
- surface inspector: fixed sample size and general ranges
- toggling bsp view no longer resets gameview
- fixed prefab browser drag-drop logic
- property editor with worldspawn settings no longer cripples fps
- fixed a crash when creating curve patches using the toolbox
- using a filter within the filedialog no longer crashes radiant when re-opening the filedialog
- fixed a crash when turning off bsp view while an omni light effect is active
- alot of small gui fixes and refactoring

---

<br>

<a name="369"></a>
## Build [[369]](https://github.com/xoxor4d/iw3xo-radiant/releases/tag/369)

### __[Breaking Changes]__
- renamed and moved all config files from 'bin' to 'bin/IW3xRadiant'
  - to keep your settings rename and move the following files:  
  -> `iw3r_czwnd_imgui.ini` to `imgui.ini`  
  -> `iw3r_dvars.cfg` to `dvars.cfg`  
  -> `iw3r_hotkeys.ini` to `hotkeys.ini`  
  -> `iw3r_toolbar.ini` to `toolbar.ini`  

### __[New Features]__
- __toolbox__ featuring all related functions for brushes / patches (surface inspector / entity properties can be integrated (default))
  - option to integrate the camera toolbar into the toolbox sidebar
- __prefab browser__ with thumbnail generation and drag to scene support (similar to model browser)
- __layer dialog__ with proper hide and freeze controls
- toast notifications
- custom __texture favourite lists__ that can be created from within radiant (add/remove selected texture to/from the list)
  - re-worked texture toolbar (no longer overlapping the texture window)

### __[General / Gui]__
- missing materials are now using a proper invalid_texture material and are no longer invisible
- disabled 'guizmo brush mode' functionality + toggle button
- bsp compile settings are now saved
- added material name and texture dimensions to surface inspector
- general under the hood gui improvements 

### __[Bug Fixes]__
- fixed an issue with brush extruding (ALT+Right Click) that could result in broken brushes
- fixed a hotkey collision between brush extruding and brush texture offsetting (holding down alt and right mouse button)
- filer dialog: fixed scrolling issues

---

<br>

<a name="360"></a>
## Build [[360]](https://github.com/xoxor4d/iw3xo-radiant/releases/tag/360)

### __[New Features]__
- d3dbsp loading and bsp/light compilation from within radiant
  + logic to quickly toggle between radiant/bsp 'worlds'
  + bsp and light compiling options
  + menubar: show compile progress, spinner and kill process option
  + automatically reload bsp after compilation
  + fx lights/spotlights visible with loaded bsp
- generate reflections within radiant (happens automatically when compiling a map (d3dbsp)
- terrain patch thickening
- stamp prefab (context menus and menubar)
- create prefab from selection (context menus and menubar)
- extrude selected brush to other brush face (ALT + Right Mouse)
- center camera on selection (menubar > view)
- help menu with links to tutorials (explaining new features etc)

### __[General]__
- increased hunkmemory from 200 to 600mb (space thats available for materials / xmodels etc)
- dropping models from the previewer into the scene no longer opens the misc_model file dialog
- added better version control
- reload specific or all xmodels (modelpreviewer options / _menubar > renderer_)
- undo's / redo's create a console print informing about the undo stack size
- general refactoring

### __[Guizmo]__
- capped max delta movement and fixed guizmo jiggle
- disabled camera mouse interactions when guizmo is hovered to fix unwanted selections / deselections
- guizmo now shows up when selecting something from within the grid window

### __[Gui]__
- fixed jellow'y behaviour of the camera / texture toolbars upon resizing the window
- the effects editor is now using the new filedialogs
- filedialog: added buttons that link to the desktop and the default path
- hotkey editor: added a filter/searchbox
- new curve and terrain patch dialogs
- added a button to collapse the texture window toolbar
- entity prefs: 'modelscale' and 'bouncefraction' are now registered as dragfloats

### __[Grid]__
- disable drawing of grid coordinates (both edge and block) when zoomed out too far
- add dvar _grid_draw_edge_coordinates_ to generally disable coordinate drawing (includes edges and block coordinates)
- add above to menubar and preferences
- add menu 'Select' to context menu (can be turned off in preferences)

### __[Renderer]__
- fake sun shader: added support for scrolling textures

### __[Effects]__
- draw fx lights/spotlights when a bsp is loaded
- FX ElemList bugfixes and makeover with menubar / toolbar + duplicate segement feature, renaming of segments and proper save-as

### __[Addons]__
- added bo3 tool textures (unpack `bo3-tool-textures.zip` and place .iwi's into `bin\IW3xRadiant\images`)

---

<br>

<a name="352"></a>
## Build [[352]](https://github.com/xoxor4d/iw3xo-radiant/releases/tag/352)
### __[Gui]__
- toolbar button "_open_" now uses the new filedialog aswell
- the open-filedialog now has a file-filter/searchbar 
- save/load the zero drop height option (toolbar option, probably an oversight by OG radiant devs)
- add menubar menu _tools_
- add rope and noise generator to _tools_ ^

### __[Rope Generator]__
- tool to generate a curve patch (rope/cable) between 2 info_null entities with options for slack, subdivision and thickness

### __[Model Previewer]__
- set default rendering technique to "fake sun"
- added model-planting buttons
- added LOD/ vertcount / surface information for the selected model

### __[Renderer]__
- added logic to visualize the sun direction (can be enabled and tweaked from the __menubar > renderer > Light/Sun Preview > Debug Sundirection__)

### __[Renderer]__
- disabled selection box when using the guizmo to translate vertices to fix deselection of vertices after translation 

---

<br>

<a name="350"></a>
## Build [[350]](https://github.com/xoxor4d/iw3xo-radiant/releases/tag/350)
### __[General]__
- iw3xradiant now checks for newer releases upon starting and will display a message within the menubar (instead of _About_) with links to the latest changelog, the github release and a direct download link 
- fixed a bug that let the mouse stay invisible when using Alt + Tab whilst moving the camera
- removed default binding for the _ToggleZ_ and _ToggleCamera_ hotkeys
- dragging models from the model previewer into the scene now automatically calls the model planting function
- entity property editor: added a dropdown menu button next to the _add new key-value-pair_ button with kvp templates
- radiant can now load xmodels with more then [__32704__] indices (now uses the same limit as iw3 [__1048576__])
- added dvar __parse_debug__ to print entity and brush info while parsing a map file (off by default) to aid with parsing errors (can be toggled within _preferences > developer_)
- added a filter for _fx_origins_ called FX to _other_ filters
- added command __center_camera_on_selection__ with default hotkey "END" (hotkey to center the camera was changed to "CTRL + END")

### __[Gui]__
- refactored alot of the underlying gui code
- all file dialogs are now done using a heavily modified version of Limeoats file dialog for Dear ImGui (https://github.com/Limeoats/L2DFileDialog)
- added an option to use the original file dialogs (preferences > gui)
- the empty entity that would normally stay when canceling the file dialogs to spawn misc_models / misc_prefabs will now be deleted automatically
- selecting models in the file dialog to spawn misc_models now previews them in the model previewer (if it is open)
- text-log within the console can now be highlighted and copied (per line only)
- removed option to render either the grid or the camera window as mainframe backgrounds
- removed the floating toolbar option

### __[Gui - Grid Context Menu]__
- sub-group entities within the create _entity list_ (similar to how og. radiant did it)
- fixed a bug that let both the old and the new context menu appear at the same time
- added ungroup entity option
- slight visual tweaks

---

<br>

<a name="340"></a>
## Build [[340]](https://github.com/xoxor4d/iw3xo-radiant/releases/tag/340)
### __[Gui]__
- update __Dear ImGui__ to v1.88+ (now comes with an event queue which should help with low fps situations)
- improvements to text-input (window can be out of focus while typing) 

### __[Gui - Camera Context Menu]__
- ported camera context menu to imgui
- holding the CTRL key whilst selecting brushes/patches by their material, will keep the context menu open (to select multiple)
- prefabs / models (any entity) will display either its name or the classname of the entity instead of $opaque
- add __texture fit / lmap__ if a single patch is selected
- add __increase / decrease subdivision__ if a single curve patch is selected
- add __enter / leave prefab__ 
  + right click a prefab with or without selecting it will present an option to enter it
  + context menu will always work and display "leave prefab", no matter what and where you click, if inside a prefab

### __[Gui - Grid Context Menu]__
- ported grid context menu to imgui (can be toggled within preferences > gui)
- removed worldspawn from context menu
- only show options valid for the current selection
- context menu will always work and display "leave prefab" if inside a prefab

### __[Gui - Vertex Edit Dialog]__
- ported vertex edit dialog to imgui
  + made hotkey open the imgui variant by default
  + add old/new toggle to __preferences > gui__
- add feature: add noise to selected vertices
  + select vertices you want to apply noise to
  + set noise scales to whatever you like (scale = units) and hit the "add noise" button

### __[Misc]__
- modelpreview: add button to refresh xmodel list
- single character hotkeys are working properly now
- revert changed hotkey for overbrightshift up/down (curve patch subdivision) to the original hotkey
- add missing effects editor toolbar image
- general clean-up and refactoring
- changed imgui window-switching hotkey from CTRL+TAB to SHIFT+TAB so it does not interfere with the grid window
- fix camera selection rectangle getting stuck when dragged out of the camera window
- camera guizmo now translates selected vertices when in vertex select mode (patches)

---

<a name="331"></a>
## Build [[331]](https://github.com/xoxor4d/iw3xo-radiant/releases/tag/331)
### __[Effects]__
Hotfix - the function effects::fx_origin_frame was accessing edit_entity each frame. This is unsave because it can point to junk memory when transitioning into and out of prefabs.

---

<a name="330"></a>
## Build [[330]](https://github.com/xoxor4d/iw3xo-radiant/releases/tag/330)
### __[Effects]__
- complete effects editor ( -- physics, light and decals )
- fix distortion effects
- radiant can now draw effect xmodels
- handle sound elements
- better play, pause, retrigger logic
- add edit-effect toolbar button
- add "effects" menu-entry
- register effect dvars
- debug plume support (text in space)
- fix nullptr assert in fx_origin frame when entering/leaving prefabs
- fix random rotation around forward axis for fx_runner elements

### __[General]__
- re-implement sunpreview shadows (default off - __menu > renderer > light preview > enable sun shadows__)
- ability to only draw shadows within a certain radius, increasing frames per second (similar to cubic clipping)
- discord rich presence displaying current loaded map or prefab (can be disabled within preferences)
- automatically load custom project file at startup

---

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
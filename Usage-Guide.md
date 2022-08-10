## Compas Fea 1 Tutorial
We recommend to go through the Compas Fea tutorials before using StrucEngLib Plugin.
https://compas.dev/compas_fea/latest/tutorial.html

## Rhino Commands
All commands are prefixed with _StrucEngLib_.
- StrucEngLibShowWindow : Opens the Main Application in Rhino
- StrucEngLibInstallDependencies : Opens dependency Installer to install Python dependencies
- StrucEngLibHelp: Shows wiki page
- StrucEngLibChangelog: Shows changelog
- StrucEngLibAbout: Shows version

## Usage Tricks
### Mouse Selecting Layers
In order to add elements or sets to StrucEngLib Plugin, select _'select...'_ button to mouse select the corresponding Rhino layer in the active document. StrucEngLib Plugin will then fill in the name of the selected layer in the text field. With _'Add Layer'_, the selected layer can subsequently be added as 'Element' or 'Set', using the radio buttons displayed below the text field. 

[[https://user-images.githubusercontent.com/2311941/183871209-6adf9d6d-8ad9-418d-b4f3-bba517fbfba6.png|width=500px]]

### Edit model code in Rhino's Python editor
Upon inspecting model code, the presented Python code can be edited in Rhino's edit Python dialog. This approach supports syntax highlighting. Press 'Open Editor' to open Rhino's Python editor. The model code is copied into clipboard and can subsequently be pasted into an empty file.

[[https://user-images.githubusercontent.com/2311941/183873097-c8067347-8221-40bc-85cc-18410e16c055.png|width=500px]]
[[https://user-images.githubusercontent.com/2311941/183873885-3b605d4c-f85a-4935-aa48-66f0e96d8310.png|width=400px]]

Upon initially launching TCLE, the menu bar will have only `File` and `Help`  
<img width="452" height="159" alt="image" src="https://github.com/user-attachments/assets/c699a9f4-29ae-4acf-909a-ce9ed3b81b6a" />

Once you create a new project or open an existing project, more buttons will appear  
<img width="624" height="31" alt="image" src="https://github.com/user-attachments/assets/12dc0772-00d0-4a6e-b59d-694130280b01" />

## Menu Bar
### File
<img width="299" height="288" alt="image" src="https://github.com/user-attachments/assets/d5dc4a73-8300-4200-9216-5e48b27e9b1b" />  

|Button|Action|
|---|---|
New Project|opens the "Custom Level Details" dialog window to start a new level.
Open Project|opens a file dialog to search for a previously saved project .TCL file and open.
Convert Old Project|for converting old levels from the previous 2.0 format to 3.0.
Save <>|Saves the active file in the editor.
Save <> As|Saves the active file and gives it a new name.
Save All|Saves all current open files in the editor.
Open Recent Projects|A quick access menu to view a list of projects you have recently opened, and you can open them from here.
Template Files|Manage the .leaf templates the TCLE has access to.
Clear Temp Files|Inside the directory where the TCLE .exe runs, you will see a `\temp\` folder. Whenever audio samples are played, they get unpacked and placed in the temp folder. This can take up space, and can be cleared at any time.
Exit|yep
Restart|closes and reopens TCLE automatically

### Edit
<img width="230" height="152" alt="image" src="https://github.com/user-attachments/assets/b40fa827-4982-4d92-a609-a8d0b7de0242" />

|Button|Action|
|---|---|
Undo|Exactly what it says
Cut, Copy, Paste|Only available when editing a .leaf|
App Preferences|Opens a menu to customize TCLE, including colors and keybinds. [See more here](https://github.com/CocoaMix86/Thumper-Custom-Level-Editor/wiki/App-Preferences)|

### View
<img width="474" height="186" alt="image" src="https://github.com/user-attachments/assets/37b1d557-1b20-4c56-87cc-5ae3321bd634" />

|Button|Action|
|---|---|
|Leaf Editor Options|Visual options that affect the .leaf editor|
|Project Explorer|Show/hide the Project Explorer pane|
|Project Properties|Show/hide the Project Properties pane|
|Fullscreen|fullscreen app mode. Covers the Windows taskbar at the bottom|

### Project
<img width="341" height="264" alt="image" src="https://github.com/user-attachments/assets/86b0069c-beee-4c5c-88fb-9f73159a4a57" />

|Button|Action|
|---|---|
|Add...|Adds a new file of that type to the project|
|Add Existing Item|If you have a file in another project and would like to clone it over to this one, you can do so with this button.|
|Regenerate Default Files|Fixes the `default.spn` and `default.xfm` files in case they get deleted or changed.|
|Add Sample Pack|Each level in Thumper has a set of samples/audio loops specific to it that work at a specific BPM. Available in this menu is a pack per level, and then 4 more for other non-BPM specific sounds like drones and dissonance.|
|Get All Sample Runtimes|Calculates all beat counts and runtimes of every sample in each .samp file in the project.|
|Export Project for Public Release|*will explain later*|

### Window
<img width="301" height="235" alt="image" src="https://github.com/user-attachments/assets/c586ace0-56da-47fe-b4fe-a8dd0b62a557" />

|Button|Action|
|---|---|
|Close Tab|Closes the current active tab in the workspace.|
|Close All Tabs in Workspace|Exactly what it says.|
|Close Other Tabs in Workspace|Closes all tabs EXCEPT the current active tab in the workspace.|
|Close Others of Same File Type|Closes all other currently open files that match the same file type (.leaf, .lvl, etc)
|Float Tab|Un-docks the active tab from the workspace, making it into its own window that can be dragged around and resized.|
|Float All Tabs|yep|
|Dock Tab|Re-docks a float tab back into the workspace it came from.|
|Close All Workspaces|Closes all workspaces.|
|Add New Workspace|Adds a new workspace tab to the existing list, auto incrementing it by 1.|

### Help
<img width="398" height="184" alt="image" src="https://github.com/user-attachments/assets/eb15db30-5577-459d-ab85-5a3f5f32948b" />

|Button|Action|
|---|---|
|Documentation|Links to some online documents helpfully compiled by community members.|
|Change Game Directory|Some functions (namely the sample playback) requires TCLE to know where you have Thumper installed. If you ever move where Thumper is installed, this option is here to point TCLE back to it.|
|About|Regular Windows .exe about info and credits.|
|Discord Server|Discord invite link for the Thumper server.|
|Github|Links to this github|
|Donate & Tip|If you like what I do, I have a ko-fi setup to accept $$|

### Project Name  
<img width="159" height="33" alt="image" src="https://github.com/user-attachments/assets/3179e585-e8b7-41d7-b568-2fc88f078a3b" />

Clicking this shows the Project Properties in the [Properties Panel](https://github.com/CocoaMix86/Thumper-Custom-Level-Editor/wiki/UI-%E2%80%90-Properties-Panel)

### Stop Audio  
<img width="150" height="34" alt="image" src="https://github.com/user-attachments/assets/1142dbf8-54e3-49e7-88ae-e7222192870b" />

In case something goes catastrophic in audio playback, or it's just not working, you can use this button to reset the entire audio engine.

### Volume Mixer  
<img width="102" height="31" alt="image" src="https://github.com/user-attachments/assets/af0169c9-5abb-46d5-833a-806add190e43" />

Opens the volume mixer  
<img width="1018" height="242" alt="image" src="https://github.com/user-attachments/assets/8c7c79ef-6c80-46c7-a56a-a4b11e4db57f" />  
This is used to adjust individual volume levels of specific objects for playback in TCLE (does not affect your level in-game).  
Clicking the slider will play the appropriate sound effect at that volume level.
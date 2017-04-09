### Add Selected To Project Specific AutoComplete
This will add the selected text to the Project Specific AutoComplete list.
### Auto Insert
By default ( enters ), { enters }, < enters >, ' enters ', " enters ", and enters . This dialog will allow you to edit that functionality.
### Code Vault
A place to store code snippets [Video Here](https://www.youtube.com/watch?v=URk_C9fE-Ok&list=UUK-F1YEzAYtczSuMxwPaRtw)
### Compile
Compiles the current project and places the exe file in the project directory. If the file upx.exe is in the AHK Studio directory it will also compress it.
### Custom Commands
Allows you to edit the Syntax, Colored Text, and Auto Menus without having to worry about an update changing things.
### FTP Servers
Duplicate menu item that I haven't removed yet...
### Github Repository
Opens a dialog to upload your script to Github.
### Google Search Selected
Opens a Google search with the currently selected text.
### Kill Process
When you run a script using AHK Studio it keeps track of the processes.  This will allow you to kill those running processes.
### MsgBox Creator
Opens a dialog for creating a MsgBox.
### Personal Variable List
Allows you to add your own personal variables to the program so when you type it will bring them up along with the standard commands.
### Project Specific AutoComplete
Nearly identical to Personal Variable List but this allows you to have words in the Auto Complete that are specific to that Project.
### Run
Executes the current Project.
### Run Comment Block
If you create a comment block with usable code and then Run Comment Block it will run what is inside that comment block.
	### Run Selected Text
Executes whatever selected text that is in the current Include.
### Settings
Re-organize the menus, change hotkeys, and quick access to the options.
### Update Github Info
Dialog for entering your Github information.


## Backup and Restore
### Full Backup
When you have your Project working properly you can do a Full Backup and it will get rid of all of the backup files that you have made since the last Full Backup.
### One Backup
Works pretty much the same as Full Backup but removes all previous Full Backups.
### Restore Current File
Brings up a dialog containing all of the backup files of the current Include. You can browse through the list of backed up Includes and then you can restore them to a previous state.
## Bookmarks
### Add Bookmark
Add a bookmark.
### Delete Bookmark
Delete a bookmark.
### Edit Custom Bookmark
This edits the custom bookmark.
### Jump To Next Bookmark
Jumps to the next bookmark.
### Jump To Previous Bookmark
Jumps to the previous bookmark.
### Manage Bookmarks
Opens a dialog so you can manage your bookmarks.
## Debug
### Auto Variable Browser
Starts Debugging with the Variable Browser automatically open.
### Debug Current Script
Debugs your current script using the debugging engine.
### Focus Studio On Debug Breakpoint
When you hit a breakpoint while debugging this option will re-focus AHK Studio if it is taken away.
### List Variables
Debugging: Shows a dialog with the current variables and their values.
### Run Program
Debugging: After you Debug the current script you use this to run the code.
### Step Into
Does the Step Into function for debugging.
### Step Out
Does the Step Out function for debugging.
### Step Over
Does the Step Over function for debugging.
### Stop Debugger
Debugging: Stops the debugger.
## Plugins
### Additional Publish
Similar to Publish but this will also get the lib functions that you do not make an #Include call to.
### Backup

### Camel
Camel Cases Selected Text.
### Clean Position Data
AHK Studio keeps track of the cursor position for all of your files.  As you delete or change the names of your projects this position data becomes obsolete.  This option gets rid of it.
### Compile Using Unicode 32
Compiles your script using Unicode 32.  Same as Compile if you use the 32 bit install of AutoHotkey.
### Download Plugins
This will download plugins.
### Increment Selected
If you have multiple selections of Value1 it will increment all following selections to Value2, Value3 and so on.

### Make One Line
Combines all selected lines with a , between them.
### Mark All Files For Update
This will trigger all of your files to save the current state.
### Paste Clipboard
Pastes your clipboard to p.ahkscript.org
### Paste To p.ahkscript.org
Pastes the current project to p.ahkscript.org
### Remove Blank Lines
Removes lines that are blank (`n`n)
### Remove Comments
Removes all text between /* */ and all ; comments
### Run Current Include
Will dynamically run the current Include
### Split Line By Comma
Plugin: Will split a line (or at least attempt to) by significant ,'s
### Test Plugin
Will reload Studio.
### Toggle Fold
Folds the current line.
### Toggle Fold All
Folds all text that can be folded.
### Toggle Fullscreen
Plugin: Gets rid of the window caption
### Update Repository
Plugin: Allows you to create and maintain a Github Repository
## Run As
### Run As Ansii
Executes the current Project using the Ansii binaries.
### Run As U32
Executes the current Project using the U32 binaries.
### Run As U64
Executes the current Project using the U64 binaries.

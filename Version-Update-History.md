###1.0.43
Re-wrote:

* Backend for Auto Indent
Added: Suggested by samardac
* If you have something selected when opening Edit/Find or Edit/Find Replace it will automatically copy that into the search field
* If you copy text while Edit/Find Replace is open it will add that text to the field that had focus
###1.0.42
Fixed: Reported by number1nub

* Code Explorer: This was one of the last things that I needed to update when I changed the entire backend for Code Explorer/Omni-Search
Fixed: Reported by GeekDude
* Main window was messed up after using Menu Editor
* #Include Dialog:
* -Adding an include using the dialog from the main file actually adds the file to the structure
* -The dialog was not opening in the same directory as the main script
Fixed:
* Laggy response in Omni-Search
* Folder names not showing in Omni-Search for files
* File/Open Folder
* Off by one on methods
* Methods and Properties being put under the wrong class
###1.0.41
Changed:

* Studio is now a plugin for itself :) Opening files now goes through the plugin system.
Fixed: Reported by hoppfrosch
* Files using ..\ were causing an issue with displaying the entire tree rather than just a simple ..\directory
Fixed: Reported by number1nub
* On file opening: Would have a tooltip that would not go away
Added:
* Options/Disable Folders In Project Explorer:
###1.0.40
Added:

* Includes now work with %A_ScriptDir%, %A_LineFile%, %A_AppData%, and %A_AppDataCommon%
Fixed:
* File/Close: Was causing some issues if you tried to close an include that is not in the same directory as the main script
* File/Close: Was not removing the information from Omni-Search
Added:
* File/Previous Scripts: You can use Up/Down at any time to change the selection
Fixed:
* Omni-Search: Properties were not coming up.
* Omni-Search: Improved speed


###1.0.39
Sped up the opening process.

Added: Suggested by GeekDude
* Support for %A_LineFile% in includes
Fixed:
* File/Publish: was not working properly with files that have includes that are not in %A_ScriptDir%
###1.0.38
Added: Requested by samardac

* Jump to: Also works with g-labels
Changed: Requested by samardac
* Find Replace: Changed the button for Replace In Current Segment to a Checkbox that changes the behavior of the find/replace to keep in the same segment or not.
###1.0.37
Added:

* ComObject Definition AHK-Studio
###1.0.36
Fixed: Reported by samardac

* Jump to
###1.0.35
Fixed: Reported by samardac

* Find Replace.
Fixed: Reported by GeekDude
* Breakpoint Issues
###1.0.34
Fixed:

* Edit/Find: Jump button was coming up as expand when there wasn't anything to expand.
* Run: Was not working if you tried to run from a file in a directory that wasn't in the main folder
* File/Remove Segment: If you removed the last segment from a different directory it would leave the structure from that old directory
Added: Requested by samardac
* File/Create Segment From Selected: Changed to FileSelectFile so you can add it to a sub-folder
###1.0.33
Added: Requested by samardac improved by toralf

* Files that are not in the same folder as the main script will have a sub-menu to organize them
* File/New Segment creates the directory structure as well
* Let me know if I broke anything.
###1.0.32
Changed:

* When changing your hotkeys in Menu Editor and you have duplicate hotkeys it will ask if you want the new hotkey to be the current one and it will remove the others.
* Edit/Go To Line: Starting line number was off by 1
* When I add a new menu item it will be placed in alphabetical order within that menu
###1.0.31
Added: Requested by samardac

* Find Replace:
* -Replace in this segment
* -Window is not modal
###1.0.30
Fixed: Reported by samardac

* Numbers were not replacing
* Buttons were not showing in Scratch Pad
###1.0.29
Fixed: Reported by GeekDude

* Scratch Pad would not allow UTF characters
* Cut was not replacing `n with `r`n
Added: Suggested by samardac
* Edit/Find Replace: Replace All
###1.0.28
Fixed:

* Help/Command Help opens to the proper help page, and also will find any open version of the help file and use that and bring it to the forground.
* Tooltips for your functions()
* Search: Reported by samardac
* -Double Click on a search item and it will jump to that item
* -The search button will now update properly and allow you to click it to jump to your selection
Added:
* Scratch Pad
* -Hotkeys to Scratch Pad Underlined text in the button combined with Alt
* -Create Project From Code: Creates a new project from what is in the scratch pad in your default project folder
Edit/Default Project Folder: Set a default project folder.
###1.0.27
Fixed: Reported by samardac

* Label colors were the same as keywords.
* Will download a new SciLexer.dll
Added: Requested by samardac
* Jump To Include
###1.0.26
Fixed: Reported by GeekDude and myself :)

* SciLexer.dll was terminating /* */ comments early
* This will download a new copy of SciLexer.dll
Added: Requested by samardac
* Edit/Find Replace
Added: Requested by lekc
* Options/Hide Indentation Guides
###1.0.25
Re-Wrote:

* Omni-Search/Code Explorer backend (may notice a slight slowdown when opening the program)
Added: Suggested by samardac
* Special Menu/Jump To/First Available
* Special Menu/Jump To/Function
* Special Menu/Jump To/Label
* Special Menu/Jump To/Class
* Special Menu/Jump To/Method
* -These can be used to find Functions, Labels, Classes, or Methods depending on where your caret is
Added: Suggested by dsewq1LYJ
* Go To Line
Fixed: Reported by dsewq1LYJ
* Line numbers when using zoom would be hidden, hit enter to fix
###1.0.24
Added: Suggested by dsewq1LYJ

* Options/Auto Close Find: When making a selection from the find window it will close the window.
###1.0.23
Changed: Suggested by a lot of people

* Ctrl+H now opens up the help file and displays the proper page rather than having a stand alone page
###1.0.22
Changed: By GeekDude

* Quick find was having some issues with \K
Changed:
* DynaRun used in Scratch Pad and Run Selected Text
Added:
* A bit of code in Scratch Pad to interface with http://files.maestrith.com/AHK-Studio/Plugins/Geekdude%20Uploader.ahk
* -Place that file in the Plugins sub-directory and restart AHK Studio
###1.0.21
Changed: Reported by visionary3

* Does not assume that all files are UTF-8 and if files are not UTF-16 (unicode) and they contain unicode characters it will default to UTF-16
Fixed: Reported by GeekDude
* Drag/Drop was not showing the correct file
Will download a new SciLexer.dll (sorry working on formatting stuff)
Added: Suggested by GeekDude
* File/Auto Update
###1.0.20
Fixed:

* Lexing color issues
* Lexer issues
* WILL DOWNLOAD SCILEXER.DLL!
Re-Added:
* %variable% state colors
Added: Suggested by samardac
* When entering an #Include and you press enter on the autocomplete, it will prompt you for the filename
* Built in functions have a separate style to usere made functions
NOTICE!
* Will download a new version of SciLexer.dll
###1.0.19
Added: Suggested by samardac

* Labels, Hotkeys, and Functions have their own styles now.
* -NOTICE! this will download a new version of SciLexer.dll
Added: Suggested by GeekDude
* Disable Auto Indent For Non Ahk Files
###1.0.18
Added:

* Shift+Enter will also trigger Auto Replacement
###1.0.17
Added: Suggested by GeekDude

* Change the timestamp in Restore Current File
###1.0.16
Added:

* Scroll wheel left and right
* Donations link
* File/Run Comment Block: Runs a block of commented text /* */ wherever your caret is
Added: Suggested by GeekDude
* Quick Find: Expands folds if it finds things that are collapsed
Fixed:
* Export will save the last directory where you exported
Added: Suggested by Bkid
* Edit/Reset Zoom
* Edit/Custom Case Settings: Add words to replace the default case of commands
###1.0.15
Fixed:

* Repo names can not have any spaces
* Omni-Search files will put the main files on top
Added:
Special Menu/Debug:
* Stepping ability
###1.0.14
Fixed:

* Scratch Pad Position
Fixed: Reported by GeekDude
* Forgot to put Chr into the auto-highlight
Added: Suggested by GeekDude
* Disabled auto-indent for files other than .ahk
Added: Suggested by Bkid
* Auto check for proxy server
* If there is no update the button is disabled
###1.0.13
Added: Suggested by Bkid

* Proxy Settings
Added:
* Options/Disable Variable List
* When uploading and updating github, the program will jump back to the upload window rather than the main window if it is open
Fixed:
* Github changed the way that repos can be created.
* ;auto_version was not adding Version=(your version number)
Added: Suggested by lanux128
* Edit/New File Template
###1.0.12
Fixed:

* Breakpoints
Added: Suggested by Run1e
* Variables defined by := are added to the AutoComplete
* Special Menu/Refresh Variable List
Fixed: Reported by lanux128
* If you did not change the currently displayed file it would still update it
###1.0.11
Fixed: Reported by GeekDude

* Duplicate menu items when updating
Fixed: Reported by jsmain
* Downloading a new version of the program was causing errors
Fixed: Reported by lexikos
* Background color (I think)
Added: Suggested by Flow_Snake
* Special Menu/AddButton: for adding buttons to the toolbar
Fixed: Reported by lexikos
* Added -DPIScale to all of the guis for those who have non-standard DPI Settings
Fixed: Reported by lexikos
* When using undo on files that are open under multiple projects the * was not being removed.
* Find window was really messed up.
Added: Requested by Don_Corleon
* Edit/Debug Settings
###1.0.10
Fixed:

* ;github_version was not updating properly
* When changing the name of your repo it was not getting the current name to add to the InputBox
Added:
* Pre-Release and Draft options to Github Repos
Testing:
* Adding additional files to the repo that are not included in the program
###1.0.9
Added: Requested by bgm and huyaowen

* Disable Backup: The backup directory will not be created and your old files will be deleted (not recommended)
* Disable Autosave: It will ask you if you want to save changes made to files
Added: Suggested by hoppfrosch
* Back/Forward history
Testing: Working on editing releases

###1.0.43
Re-wrote:
-Backend for Auto Indent
Added: Suggested by samardac
-If you have something selected when opening Edit/Find or Edit/Find Replace it will automatically copy that into the search field
-If you copy text while Edit/Find Replace is open it will add that text to the field that had focus
###1.0.42
Fixed: Reported by number1nub
-Code Explorer: This was one of the last things that I needed to update when I changed the entire backend for Code Explorer/Omni-Search
Fixed: Reported by GeekDude
-Main window was messed up after using Menu Editor
-#Include Dialog:
--Adding an include using the dialog from the main file actually adds the file to the structure
--The dialog was not opening in the same directory as the main script
Fixed:
-Laggy response in Omni-Search
-Folder names not showing in Omni-Search for files
-File/Open Folder
-Off by one on methods
-Methods and Properties being put under the wrong class
###1.0.41
Changed:
-Studio is now a plugin for itself :) Opening files now goes through the plugin system.
Fixed: Reported by hoppfrosch
-Files using ..\ were causing an issue with displaying the entire tree rather than just a simple ..\directory
Fixed: Reported by number1nub
-On file opening: Would have a tooltip that would not go away
Added:
-Options/Disable Folders In Project Explorer:
###1.0.40
Added:
-#Includes now work with %A_ScriptDir%, %A_LineFile%, %A_AppData%, and %A_AppDataCommon%
Fixed:
-File/Close: Was causing some issues if you tried to close an include that is not in the same directory as the main script
-File/Close: Was not removing the information from Omni-Search
Added:
-File/Previous Scripts: You can use Up/Down at any time to change the selection
Fixed:
-Omni-Search: Properties were not coming up.
-Omni-Search: Improved speed
###1.0.39
Sped up the opening process.
Added: Suggested by GeekDude
-Support for %A_LineFile% in includes
Fixed:
-File/Publish: was not working properly with files that have includes that are not in %A_ScriptDir%
###1.0.38
Added: Requested by samardac
-Jump to: Also works with g-labels
Changed: Requested by samardac
-Find Replace: Changed the button for Replace In Current Segment to a Checkbox that changes the behavior of the find/replace to keep in the same segment or not.
###1.0.37
Added:
-ComObject Definition AHK-Studio
###1.0.36
Fixed: Reported by samardac
-Jump to
###1.0.35
Fixed: Reported by samardac
-Find Replace.
Fixed: Reported by GeekDude
-Breakpoint Issues
###1.0.34
Fixed:
-Edit/Find: Jump button was coming up as expand when there wasn't anything to expand.
-Run: Was not working if you tried to run from a file in a directory that wasn't in the main folder
-File/Remove Segment: If you removed the last segment from a different directory it would leave the structure from that old directory
Added: Requested by samardac
-File/Create Segment From Selected: Changed to FileSelectFile so you can add it to a sub-folder
###1.0.33
Added: Requested by samardac improved by toralf
-Files that are not in the same folder as the main script will have a sub-menu to organize them
-File/New Segment creates the directory structure as well
-Let me know if I broke anything.
###1.0.32
Changed:
-When changing your hotkeys in Menu Editor and you have duplicate hotkeys it will ask if you want the new hotkey to be the current one and it will remove the others.
-Edit/Go To Line: Starting line number was off by 1
-When I add a new menu item it will be placed in alphabetical order within that menu
###1.0.31
Added: Requested by samardac
-Find Replace:
--Replace in this segment
--Window is not modal
###1.0.30
Fixed: Reported by samardac
-Numbers were not replacing
-Buttons were not showing in Scratch Pad
###1.0.29
Fixed: Reported by GeekDude
-Scratch Pad would not allow UTF characters
-Cut was not replacing `n with `r`n
Added: Suggested by samardac
-Edit/Find Replace: Replace All
###1.0.28
Fixed:
-Help/Command Help opens to the proper help page, and also will find any open version of the help file and use that and bring it to the forground.
-Tooltips for your functions()
-Search: Reported by samardac
--Double Click on a search item and it will jump to that item
--The search button will now update properly and allow you to click it to jump to your selection
Added:
-Scratch Pad
--Hotkeys to Scratch Pad Underlined text in the button combined with Alt
--Create Project From Code: Creates a new project from what is in the scratch pad in your default project folder
Edit/Default Project Folder: Set a default project folder.
###1.0.27
Fixed: Reported by samardac
-Label colors were the same as keywords.
-Will download a new SciLexer.dll
Added: Requested by samardac
-Jump To Include
###1.0.26
Fixed: Reported by GeekDude and myself :)
-SciLexer.dll was terminating /* */ comments early
-This will download a new copy of SciLexer.dll
Added: Requested by samardac
-Edit/Find Replace
Added: Requested by lekc
-Options/Hide Indentation Guides
###1.0.25
Re-Wrote:
-Omni-Search/Code Explorer backend (may notice a slight slowdown when opening the program)
Added: Suggested by samardac
-Special Menu/Jump To/First Available
-Special Menu/Jump To/Function
-Special Menu/Jump To/Label
-Special Menu/Jump To/Class
-Special Menu/Jump To/Method
--These can be used to find Functions, Labels, Classes, or Methods depending on where your caret is
Added: Suggested by dsewq1LYJ
-Go To Line
Fixed: Reported by dsewq1LYJ
-Line numbers when using zoom would be hidden, hit enter to fix
###1.0.24
Added: Suggested by dsewq1LYJ
-Options/Auto Close Find: When making a selection from the find window it will close the window.
###1.0.23
Changed: Suggested by a lot of people
-Ctrl+H now opens up the help file and displays the proper page rather than having a stand alone page
###1.0.22
Changed: By GeekDude
-Quick find was having some issues with \K
Changed:
-DynaRun used in Scratch Pad and Run Selected Text
Added:
-A bit of code in Scratch Pad to interface with http://files.maestrith.com/AHK-Studio/Plugins/Geekdude%20Uploader.ahk
--Place that file in the Plugins sub-directory and restart AHK Studio
###1.0.21
Changed: Reported by visionary3
-Does not assume that all files are UTF-8 and if files are not UTF-16 (unicode) and they contain unicode characters it will default to UTF-16
Fixed: Reported by GeekDude
-Drag/Drop was not showing the correct file
Will download a new SciLexer.dll (sorry working on formatting stuff)
Added: Suggested by GeekDude
-File/Auto Update
###1.0.20
Fixed:
-Lexing color issues
-Lexer issues
-WILL DOWNLOAD SCILEXER.DLL!
Re-Added:
-%variable% state colors
Added: Suggested by samardac
-When entering an #Include and you press enter on the autocomplete, it will prompt you for the filename
-Built in functions have a separate style to usere made functions
NOTICE!
-Will download a new version of SciLexer.dll
###1.0.19
Added: Suggested by samardac
-Labels, Hotkeys, and Functions have their own styles now.
--NOTICE! this will download a new version of SciLexer.dll
Added: Suggested by GeekDude
-Disable Auto Indent For Non Ahk Files
###1.0.18
Added:
-Shift+Enter will also trigger Auto Replacement
###1.0.17
Added: Suggested by GeekDude
-Change the timestamp in Restore Current File
###1.0.16
Added:
-Scroll wheel left and right
-Donations link
-File/Run Comment Block: Runs a block of commented text /* */ wherever your caret is
Added: Suggested by GeekDude
-Quick Find: Expands folds if it finds things that are collapsed
Fixed:
-Export will save the last directory where you exported
Added: Suggested by Bkid
-Edit/Reset Zoom
-Edit/Custom Case Settings: Add words to replace the default case of commands
###1.0.15
Fixed:
-Repo names can not have any spaces
-Omni-Search files will put the main files on top
Added:
Special Menu/Debug:
-Stepping ability
###1.0.14
Fixed:
-Scratch Pad Position
Fixed: Reported by GeekDude
-Forgot to put Chr into the auto-highlight
Added: Suggested by GeekDude
-Disabled auto-indent for files other than .ahk
Added: Suggested by Bkid
-Auto check for proxy server
-If there is no update the button is disabled
###1.0.13
Added: Suggested by Bkid
-Proxy Settings
Added:
-Options/Disable Variable List
-When uploading and updating github, the program will jump back to the upload window rather than the main window if it is open
Fixed:
-Github changed the way that repos can be created.
-;auto_version was not adding Version=(your version number)
Added: Suggested by lanux128
-Edit/New File Template
###1.0.12
Fixed:
-Breakpoints
Added: Suggested by Run1e
-Variables defined by := are added to the AutoComplete
-Special Menu/Refresh Variable List
Fixed: Reported by lanux128
-If you did not change the currently displayed file it would still update it
###1.0.11
Fixed: Reported by GeekDude
-Duplicate menu items when updating
Fixed: Reported by jsmain
-Downloading a new version of the program was causing errors
Fixed: Reported by lexikos
-Background color (I think)
Added: Suggested by Flow_Snake
-Special Menu/AddButton: for adding buttons to the toolbar
Fixed: Reported by lexikos
-Added -DPIScale to all of the guis for those who have non-standard DPI Settings
Fixed: Reported by lexikos
-When using undo on files that are open under multiple projects the * was not being removed.
-Find window was really messed up.
Added: Requested by Don_Corleon
-Edit/Debug Settings
###1.0.10
Fixed:
-;github_version was not updating properly
-When changing the name of your repo it was not getting the current name to add to the InputBox
Added:
-Pre-Release and Draft options to Github Repos
Testing:
-Adding additional files to the repo that are not included in the program
###1.0.9
Added: Requested by bgm and huyaowen
-Disable Backup: The backup directory will not be created and your old files will be deleted (not recommended)
-Disable Autosave: It will ask you if you want to save changes made to files
Added: Suggested by hoppfrosch
-Back/Forward history
Testing: Working on editing releases
###1.0.8
Fixed: Reported by hoppfrosch
-When multiple includes are edited and saved, saved * notifications are removed from all multiples.
Added: Requested by hoppfrosch
-Version number in Help/About
Added:
-Menu Editor:
-- Added hotkeys to the search field so that you can sort by them.
-- Sort Sub-Menus
Fixed:
-Bookmarks were getting messed up
Added: Suggested by hoppfrosch
-Manage Bookmarks
-Auto Menu for #SingleInstance was not working
###1.0.7
Fixed: Reported by huyaowen
-Labels did not take into account Unicode.
###1.0.6
Added: Suggested by hoppfrosch
-Entering ? into Omni-Search will show a list of all prefixes.
-Property Search with the prefix of .
-Clear Bookmark
-Jump To Previous/Next Bookmark
Fixed:
-Right clicking on Code Explorer caused a jump to a different segment
###1.0.5
Fixed: Reported by oldbrother
-Some include files were not opening and displaying.
###1.0.4
Added: Suggested by Don Corleon
-Place an icon in the directory with your project and it will add it to the compiled exe
Fixed: Reported by Don Corleon
-Scratch Pad menu item is back
###1.0.3
Added: Requested by hoppfrosch
-Cancel/Accept buttons on the hotkey entry window
-Menu Editor: search feature
Fixed: Requested by GeekDude and hoppfrosch
-Sub menus inside of menus were appearing at the bottom
###1.0.2
Added: Suggested by hoppfrosch
-Bookmarks
Fixed:
-When adding more than 1 plugin at a time it would cause it not to work.
Fixed: Reported by GeekDude
-Bookmarks can move
###1.0.1
Fixed: Reported by hoppfrosch
-Window title not updating until you click in the edit area
-When using the same include file in more that 1 project
--Code Explorer was not showing the information under all of the project headings
Fixed: Reported by GeekDude and hoppfrosch
-When Drag/Drop files it would not display the newly dragged file as the current file.
Added:
-If you have included the same file in more than one project and you edit that file, it will update them both
Fixed: Reported by KeyboardCat
-Closing files should only close main not includes
###1.0.0
Initial Release:
-Updating all of the old urls
Fixed: Reported by hoppfrosch
-#Include directories were showing up in the project explorer.
-#Include (directory name) will change the base directory in studio
###0.101.27
Added: Suggested by hoppfrosch
-Github Releases are automatically added to your repos
###0.101.26
Added:
-Plugins will be visible to Omni-Search
Fixed: 
-Plugins menu will re-build after using the menu editor
Changed: Suggested by hoppfrosch
-Things inside of /* */ comments are not indexed (may have to have an option if it causes a slowdown for users)
Added: Suggested by hoppfrosch
-Menu items can now have icons
###0.101.25
Changed: Edited by hoppfrosch
-Social corrections that I missed :) thanks!
Removed:
-Backward compatibility for toolbars created in MUCH older versions.
Added: Suggested by hoppfrosch
-Fold All,Unfold All,Fold Current Level,Unfold Current Level,Fold Level X,Unfold Level X
###0.101.24
Changed:
-Omni-Search: Changed the fuzzy search a bit.
Added:
-Framework for plugins
###0.101.23
Added:
-Ctrl+ Add Function Call: Inserts a function using the required variables
Fixed:
-Context Sensitive is a bit more reliable
-When editing functions such as RegExMatch() it should be more accurate
Added: Suggested by GeekDude
-When editing a call to a function it displays the required fields
Changed:
-Re-wrote the backend for Omni-Search to make adding things a bit easier
###0.101.22
Changed: Suggested by GeekDude
-Check to see if Studio is Always-On-Top and adjust the dialog windows accordingly
###0.101.21
Fixed:
-Error with Previous Scripts
-Error with Sort Selected
###0.101.20
Fixed:
-StatusBar was not displaying proper text
Changed:
-Auto Insert,Icon Browser,Code Vault,Upload,Edit Replacements,Find,FTP Servers,Github Repository,Menu Editor,Personal Variable List,Previous Scripts,Restore Current File,Scintilla Code Lookup,Sort Selected,
###0.101.19
Fixed:
-Small error when clicking focus was causing the mouse button to stay clicked
Changed: Suggested by GeekDude
-Copied text is converted from `n to `r`n
Changed: Suggested by oldbrother
-Adding ;* to your include lines will only block it from the Code Explorer.
###0.101.18
Added: Suggested by oldbrother
-Adding ;* to the end of your include line will cause that file to not be included in the Code Explorer (reboot required)
###0.101.17
Changed:
-Cleaning up the Github class
Fixed:
-Ctrl+H help will popup in front of the window properly
###0.101.16
Added:
-The ability to build a version using Ctrl+Up/Down and F1 in the upload window
-Local files for Github Repos will not update until you get a confirmation of successful upload
###0.101.15
Added:
-The ability to add version information from the Github Repository window
###0.101.14
Changed:
-Both Upload and Github Repository version info has changed.
Fixed:
-Github changed the API
###0.101.13
Changed:
-Adding an easy way to update Github
###0.101.12
Changed:
-Inputboxes popup in relevant to where they are needed rather than in the center of the main window
###0.101.11
Added:
-Options/Warn Overwrite On Export
###0.101.10
Fixed:
-Added in proper offsets for utf-8 characters for searches and Code Explorer/Omni-Search
Fixed:
-Small issue with Edit/Find using Search In All Files
###0.101.9
Fixed:
-PLEASE!!! download the update. I had forgotten to add the date to the Commands.xml and it was re-downloading it every time you run the program.  Thank you.
Changed:
-Changed the online help from Google Code to Github
###0.101.8
Added: Suggested by djvj
-Previous/Next file wraps around.
Fixed:
-Variable %var% and %error state re-added to themes
Added: Reported by GeekDude
-Numput and Numget were not a part of the highlight
###0.101.7
Changed: Suggested by djvj
-full path name in the caption bar
-* for edited file is at the beginning of the filename rather than the end.
Added: Suggested by djvj
-Character count in status bar
-Jump between files using the back/forward buttons on your mouse
-File state changed outside of AHK Studio can be changed inside of AHK Studio
###0.101.6
Added: Suggested by Don Corleon
-Ability to turn off the auto advance on "
###0.101.5
Fixed: Reported by Don Corleon
###0.101.4
Added:
-When you remove a file from your project and then upload the changes to github it will remove the file from your repo
###0.101.3
Removed:
-A bunch of old commented code and a function that was not used
###0.101.2
Added: Suggested by Don Corleon
-Directory structure is kept when using GitHub Repositories
###0.101.1
Changed:
-Github integration.  Works nearly the same, but the background has totally changed for the better
###0.101.0
Fixed: Reported by Don Corleon
-Hotkey for Run was causing Scratch Pad to lock up 
###0.100.99
Adding:
-Github Repository: Tools/Github Repository
###0.100.98
Fixed: Reported by KeyboardCat
-Context Sensitive Help was not displaying the correct information.
###0.100.97
Fixed:
-Ctrl+H: added NumGet and a few of the built in functions to the list
###0.100.96
Added:
-Remove Code Vault entries
###0.100.95
Changed:
-Enable Close On Save rather than Disable Close On Save
###0.100.94
Fixed: Reported by GeekDude
-Includes can have #Include %A_LineFile%\.. in them and not create a file called ..
###0.100.93
Added: Suggested by Run1e
-Pressing " twice will cause it to move to the end of the ""
###0.100.92
Fixed: Reported by GeekDude
-Creating new files was causing an issue
###0.100.91
Added: Suggested by Don Corleon
-Sort Menu Items Alphabetically
###0.100.90
Fixed:
-Code Vault
-Hotkeys work in Scratch Pad.
-Quick Find Multi Line
###0.100.89
Fixed: Reported by GeekDude
-ATTENTION! A new version of SciLexer.dll will be downloaded.
-"'" characters will not trigger "" style.
###0.100.88
Fixed: Reported by GeekDude
-Scratch pad and auto-indent issues
###0.100.87
Added:
-File/Export: Remembers the last directory that you exported the file to.
###0.100.86
Updated:
-Edit Replacements: Select a replacement and edit the replacement value and it will update.
Added: With ideas from AtmaX
-Replacements can now contain additional inputs.
Added:
-Auto Set Area On Quick Find
###0.100.85
Added:
-When you have multiple displayed duplicates (white boxes around text) Ctrl+Shift+Click will select them.
###0.100.84
Improved:
-Open,New,Close Hopefully fixed the incorrect file displayed.
###0.100.83
Changed: Suggested by GeekDude &amp; Don_Corleon
-Resizable Scratch Pad
###0.100.82
Added: Suggested by tidbit
-Options/Highlight Current Area: Highlights areas by indentation.
###0.100.81
Fixed:
-Closing files now clears out all of the Segments from the Omni Search
Added:
-Special Menu/Words In Document: Displays all words in a document longer than 2 letters.
###0.100.80
"Fixed:" Reported by GeekDude
-Clicking on custom toolbar buttons was causing an issue
###0.100.79
Added: Suggested by GeekDude
Options/Disable Close On Save
###0.100.78
Removed:
-left in a msgbox.
-Auto Menu only triggers if there is no ,
###0.100.77
Added: Suggested by GeekDude
-Quick Find Regex Setting for Multi-Line
###0.100.76
Added:
-Hotkey display in Omni-Search for menu items
###0.100.75
Added:
-Delete Matching Brace
###0.100.74
Fixed: Reported by GeekDude
-Paste into Scratch Pad did not auto-indent
###0.100.73
Added:
-In the find window there is now a toggle comment which will comment out the line that the text is found in.
###0.100.72
Changed: NOTICE! New Scilexer.dll will be downloaded
-Fixed an error that was causing multi-line comment blocks to end pre-maturely
-Updated to SciLexer v. 3.4.4 which gave me the ability to remove some code
###0.100.71
Added:
-Special Menu:Highlight to Matching Brace
###0.100.70
Changed:
-Help window will popup at a slightly different size
###0.100.69
Changed: Reported by KeyboardCat
-Files in an error state can not be edited properly
###0.100.68
Added: Suggested by joedf
-Help window will be maximized if the main window is max
###0.100.67
Added:
-Help/Command Help: Looks up the command in the help file
###0.100.66
Changed: Reported by KeyboardCat
-Adding segments that already exist causes major problems.
###0.100.65
Added: Suggested by KeyboardCat
-Currently selected file will be in the Window Title.
###0.100.64
Added:
-Search in multiple selecions: http://i.imgur.com/LATm2TA.gif
Suggested by KeyboardCat:
-Special Menu/Remove Current Selection
###0.100.63
Issue reported by KeyboardCat
-Code explorer causing memory overload
###0.100.62
Fixed: Reported by GeekDude
-Folding was causing position issues
###0.100.61
Changed:
-RemoveSpacesFromAroundCommas: now removes all spaces at once.
###0.100.60
Fixed: Reported by GeekDude
-Files with #includes that have / in the path were not opening correctly
###0.100.59
Added:
-With multiple duplicate text selected pressing Ctrl+A will select all duplicates
###0.100.58
Added: Suggested by Run1e
-Show multiple duplicates (3 or more characters)
-Select Next Duplicate
###0.100.57
Added:
-Virtual Space
-Export: Creates a compiled AHK file with all includes and saves it to the specified file.
###0.100.56
Fixed:
-Reduced flicker when moving lines up and down
Fixed: Reported by GeekDude
-lines that start with ;{ would indent
###0.100.55
Changed:
-Scratch Pad:Pressing escape when autocomplete is visible will not close the scratch pad
###0.100.54
Fixed: Found by GeekDude
-Adding {} on a blank line was not causing edited indicator to show.
Added: Suggested by hunter99
-Edit/Widths: Sliders for Project and Code Explorers
-Edit/Compare: Compares 2 or more files being viewed in AHK Studio (Must have multiple scintilla windows open)
-Clear Line Status: Clears all visible Projects status
###0.100.53
Fixed: Reported by geekdude
-() issue
###0.100.52
Updated:
-SciLexer.dll
###0.100.50
Changed:
-Special Menu/Code Vault: Defaults to the treeview and hitting enter with the code name highlighted inserts the code.
-File/Previous Scripts: Is now searchable
###0.100.49
Added: Suggested by tidbit
-Special Menu/Tab To Next Comma and Tab To Previous Comma
###0.100.48
Added: Suggested by GeekDude
-Options/Tab Width
-Edited lines indicator working with multiple selections
###0.100.47
Added: Suggested by Jigga
-Hide the Project Explorer
-Zoom state is saved
###0.100.46
Updated:
-Special Menu/Toggle Multiple Line Comment: It now actually toggles
-Edited lines notification is a bit more accurate
-Omni-Search: Some of your searches may come up differently
###0.100.45
Fixed:
-Adding Segments was causing an issue.
###0.100.44
Added: Suggested by tidbit
-Edited lines are marked
-Special Menu/Clear Line Status
###0.100.43
Added:
-RemoveSpacesFromAroundCommas: mostly for me.
###0.100.42
Changed: Reported by Run1e
-Removed the Ctrl+Alt+P hotkey
###0.100.41
Changed:
-Increased the timer for the auto menu so that it is more reliable
###0.100.40
Added: Suggested by AfterLemon
-Options/Autocomplete Enter Newline: Automatically goes to a new line after auto-completing with enter
-Selected count
###0.100.39
Added: Suggested by Ronins
-Special Menu/Refresh Code Explorer: You can still right click to refresh, but this gives you the ability to have a hotkey
-File/Run As:Allows you to run programs using A32, U32, and U64
###0.100.38
Added:
-Special Menu/Code Vault:Create Segment option.
###0.100.37
Added: Suggested by Ronins
-Options/Hide Code Explorer:Frees up some room.
-File/Previous Scripts:Closed files will appear here
###0.100.36
Changed:
-Pressing Escape when having multiple selections active will clear all selections other than the main.
-Quick Find will select the next match after the caret.
###0.100.35
Added:
-File/Debug Current Script
###0.100.34
Added:
-Set Breakpoint: Click to the right of the line number to add/remove a breakpoint for debugging.
###0.100.33
Fixed:
-Adding buttons to the toolbars was causing an issue
-Omni_Search:Re-added in the path for ^file search
###0.100.32
Changed:
-Quick Find:Now all you need to do is enter a search term and press Enter to skip to the next found. Shift+Enter jumps to the previous found.
-Debugging:Added some functionality
Added:
-OutputDebug support: Not quite as stable as I would like it, but I need some feedback to see if it works for others
###0.100.31
Added:
-StdOut support (I hope)
###0.100.30
Changed:
-Omni-Search: Search improvements.
-Check For Update:Should only allow updates if there is an update.
###0.100.29
Re-Added:
-Code Explorer: with new features: Right Click to Refresh
###0.100.28
Added: Suggested by GeekDude
-Edit/Previous Found:
###0.100.27
Fixed: Reported by Run1e
-Launching Omni-Search from Omni-Search was causing an issue.
-Themes were messed up.
Added: Suggested by Run1e
-Control+Backspace in Omni-Search deletes back a word
###0.100.26
Added: Suggested by Run1e
-Special Menu/Create Launcher: Creates an exe that you can add to your taskbar.
###0.100.25
Removed:
-Code Explorer
Replaced with:
Omni Search:
Hotkeys for Omni Search:
-Control+Alt+O
-Alt+J brings up with ^ preset
-Alt+S brings up with ^ preset (for backward compatability from Jump To Project)
--If your search term starts with a:
---{ it will filter to classes
---( it will filter to functions
---[ it will filter to methods
---@ it will filter to menu items
---^ it will filter to files
---&amp; it will filter to hotkeys
###0.100.24
Where to begin:
Fixed: Reported by GeekDude
-Auto Add: was not adding at all.(sorry)
Fixed:
-Edit/Find:Without regex was causing an issue
Added:
-Methods to Classes: Code Explorer now has methods under the classes
###0.100.23
Edited: Reported by Andy Anderson
-Version number: I accidently hard coded the version number. Sorry
###0.100.22
Changed: Suggested by GeekDude
-Treeview selecting files was acting odd
-Auto indent was happening without full auto
Added: Suggested by GeekDude (and others)
-Edit/Auto Insert: Setup which keys will automatically add another eg () {} &lt;&gt; "" ''
###0.100.21
Fixed:
-%variables% after a , were not coloring correctly
Added: Suggested by GeekDude
-Class Extensions are found
-File edited notification
###0.100.20
Added:
-Duplicate hotkeys will show a messagebox
Changed:
-Color entry in hex mode using RGB rather than BGR
-Change Brace Highlight Color
###0.100.19
Fixed: Reminded by joedf
-Default font has been updated to work with the new scheme
-Add Spaces before, after, and before and after commas
Changed:
-Size and look of the Omni Search box
###0.100.18
Added: Suggested by Run1e (but not complete as of yet)
-Hotkeys are Control+Alt+O for the Omni Search,Alt+Shift+O for the Menu Search, and Alt+Shift+O for the File Search
-Special Menu/Omni Search,Menu Search,File Search:Type in a search query for a @menu item or a ^filename and it will find it for you
###0.001.17
Merged this project with GitHub. I hope to keep it up to date.
###0.001.16
Added: Option to have it off suggested by Run1e
-Options/Center Caret
###0.001.15
Changed:
-Special Menu/Split Code: You can select Multiples
###0.001.14
Fixed:
-It is no longer required to re-start the program to publish, or upload your scripts.  Sorry about that.
###0.001.13
Added:
-Split Code: Helps with splitting code
###0.001.12
Changed: Suggested by tomoe_uehara
-Slight GUI Changes for Help/About and Edit/Menu Editor
-Improved hotkey detection
###0.001.11
Changed: Suggested by tomoe_uehara
-Hotkeys pick up the modifier keys
###0.001.10
Added: Suggested by Sanctus
-Variable colors %variable% are different to normal text colors, and if you do not define a variable properly there is now an error state
NOTICE!!!
-Scilexer will re-download as I had to update it to get the variable coloring to work :)
###0.001.9
Added: Suggested by joedf
-Display Style At Caret: Edit/Theme under Options.
###0.001.8
Added: Suggested by GeekDude
-Selecting Edit file before the program is open now works.
###0.001.7
Fixed:
-Code Vault: Was not pasting into the script.
###0.001.6
Added:
-Code Explorer: Displays functions, labels, hotkeys, and classes in a treeview to the right
Fixed:
-Multiple edit window issue
-Flashing gui on resize
###0.001.5
Changed: Suggested by Don Corleon
-Code vault saves when you close the window.
###0.001.4
Changed: Suggested by tomoe_uehara
-Brace Highlight is done before and after ({&lt;[
###0.001.3
Added: Suggested by tomoe_uehara
-Download Error Checking
###0.001.2
Fixed:
-When adding a { on a line by itself it was causing an issue.
###0.001.1
Added: Suggested by budRich
-Notification when exporting themes.
###0.001.0
Moving from Alpha to Beta:
-I think it is time.  Let me know if you find any issues
###0.000.001.71
Changed: Suggested by GeekDude
-Quick Find requires an enter to do the search
###0.000.001.70
Changed:
-Special Menu/Code Vault: Resized the window a bit
###0.000.001.69
Fixed: Reported by GeekDude
-Using arrow keys while using Quick Find was causing an issue
###0.000.001.68
Added: Suggested by tomoe_uehara
-Matching Brace Highlighting
-Highlight Nearest Brace
###0.000.001.67
Added:
-Exporting of themes
-Importing of themes
###0.000.001.66
Added:
-Special Menu/Code Vault: A place to store your code snippets
###0.000.001.65
Added: Suggested by halfblake
-Double Clicking on the Systray Icon will show the main GUI
###0.000.001.64
Re-Ordered:
-Changed the way that the code is layed out.
###0.000.001.63
Added:
-Special/Sort Selected: Select some text, tell it how to sort it, and replace the selected when you have it the way you want it.
Fixed:
-Commands were not showing up in the drop down lists
###0.000.001.62
Changed:
-Highlight Colors
###0.000.001.61
Fixed:
-Quick Search will work if your search area starts at 0
-Renamed Quick Search to Quick Find
-Edit/Replace Selected will now convery `r,`n,\r,\n to actual Chr(13)
###0.000.001.60
Fixed:
-Remove Current Segment working again.
###0.000.001.59
Fixed:
-Publish works faster now
###0.000.001.58
Added:
-Scratch Pad has all of the features that the main editors have.
###0.000.001.57
Added:
-MsgBox Creator
###0.000.001.56
Changed: Reported by GeekDude
-Main files will not have the includes stripped from them to load the files
###0.000.001.55
Added: Thanks to GeekDude
-The ability to set AHK Studio as Default Editor (Must run the program as Admin though)
###0.000.001.54
Added:
-Options/Small Icons to change the size of the toolbar icons
###0.000.001.53
Added:
-Run Selected Text
###0.000.001.52
Fixed: Reported by GeekDude
-You could try to move top level menu items up higher
###0.000.001.51
Added: With a lot of input from GeekDude
-Scratch Pad
###0.000.001.50
Fixed:
-Menu Creator
###0.000.001.49
Fixed:
-Debugging was not cleanly disconnecting from scripts
###0.000.001.48
Fixed:
NOTICE!
SciLexer.dll will download
-AutoComplete was coming up at position 0 and causing issues
-Folding Issues
###0.000.001.47
Fixed: Reported by Ex0r
-Theme options need to be clicked or press enter to activate
###0.000.001.46
Fixed:
-File Loading too many files
###0.000.001.45
Fixed:
-Find
###0.000.001.44
Added:
Using left and right with multiple Selections will adjust the other selections.
###0.000.001.43
Fixed: Reported by GeekDude
-Separators were not re-loading
###0.000.001.42
NOTICE!
-There has been an update to the SciLexer.dll file
--It will be downloading a new version.
Changed:
-Auto-Indent was not quite as good as I had hoped
###0.000.001.41
Fixed: Reported by GeekDude
-Restoring from backups works with Unicode
###0.000.001.40
Added: Suggested by budRich
-Hex Code Color Editing.
###0.000.001.39
Fixed:
-When downloading themes it will update with the name of the theme and author in the theme window
###0.000.001.38
Fixed: Reported by GeekDude
-Unicode Errors
###0.000.001.37
Fixed:
-Debugging will select the error in your script
###0.000.001.36
Fixed: Reported by budRich
-File opening errors
###0.000.001.35
Added:
-Debugging will select an error when present (most of the time.)
###0.000.001.34
Fixed:
-Rebar bands will remember where they were and what size they were
###0.000.001.33
Fixed:
-issue with Context Sensitive Help
###0.000.001.32
Added:
-Debugging
###0.000.001.31
Changed:
-When using the quick find hotkey or menu item it will automatically set the selection that is current
###0.000.001.30
Added:
-Icon in the dll
###0.000.001.29
Fixed: Reported by GeekDude
-Toggled menu items were not functioning properly
###0.000.001.28
Added:
-Clear selection
###0.000.001.27
Added:
-The ability to add Menu Functions as buttons
###0.000.001.26
Added:
-The ability to add Quick Launch icons
###0.000.001.25
Changed: Suggested by GeekDude
-Multi-line variables using () do not indent when using auto-indent
Fixed:
-Changing theme will also fix the file explorer
###0.000.001.24
Fixed: reported by GeekDude
-Could not type { in the quick search bar
###0.000.001.23
Added:
-Download Theme
###0.000.001.22
Added: Requested by GeekDude
-Show White Space
###0.000.001.21
Added:
-Restore Current File
###0.000.001.20
Fixed: Reported by GeekDude
-Exit
###0.000.001.19
Added:
-Custom Highlight Text
Fixed: reported by GeekDude
-Icon Browser was not resetting properly
-Added -refresh for the icon browser
###0.000.001.18
Added:
-Control+Click on a toolbar button to change its icon. Can be images, or icons from other files.
-Personal Variable List
###0.000.001.17
Fixed: Repored by GeekDude
-Toolbar causing instability issues.
###0.000.001.16
Fixed: Repored by GeekDude
-Unicode.
###0.000.001.15
Fixed: reported by GeekDude
-Show caret line was not displaying in the theme editor
###0.000.001.14
Added:
-Gist Posting.
###0.000.001.13
Added:
NOTE!! you will need to go to Edit/Theme and click on  reset to default for EOL colors to work properly.
-Options menu for a few quick set options.
###0.000.001.12
Added:
-Partial theme editing.
###0.000.001.11
Added:
-Fix Indent on delete of a { or }
-Uploads :)
###0.000.001.10
Added:
-When using Move Selected Lines Up/Down I added a timer when using Full Auto because it was causing issues.
###0.000.001.9
Added:
-Create Segment From Selected
###0.000.001.8
Changed: Suggested by GeekDude
-Indentation
###0.000.001.7
Added:
-Auto-Indent
-lots of bug fixes...and some bugs I am sure
###0.000.001.6
Changed:
###0.000.001.5
Changed:
-Check for update=Auto update
###0.000.001.4
Fixed:
-Menus getting doubled after move
###0.000.001.3
Fixed: suggested by GeekDude
-Settings were not saved on auto-update
-Menu editing advice
###0.000.001.2
Fixed:
-Menu editor was jumpy.
-Menu items are moved above the parent when Ctrl+Left
-Height of the Quick Search band is variable
###0.000.001.1
Added:
-Quick Search
###0.000.001.0
-Pre-Pre-Pre-Alpha
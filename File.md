###Check For Update
Goes out to the web and downloads the latest version information and displays it. There is a button that will download the latest version at the bottom of the window.

###Close
Closes the current file.

###Compile
Compiles the current project and places the exe file in the project directory. If the file upx.exe is in the AHK Studio directory it will also compress it.

###Create Segment From Selection
Adds a new segment to your project using the selected text.

###Debug Current Script
Debugs your current script using the debugging engine.

###Exit
Exits the program. This saves all of your edited files and saves the old version to %A_ScriptDir%\Backup.

###Export
Compiles all of the Segments of a Project and saves it to a file.

###Full Backup
When you have your Project working properly you can do a Full Backup and it will get rid of all of the backup files that you have made since the last Full Backup.

###New
Creates a new project.

###New Segment
Creates a new Segment for the current Project (adds an include)

###Open
Opens an AHK file for editing.

###Open Folder
Opens an explorer window to the folder where the current Project is stored.

###Previous Scripts
Opens a gui that shows the scripts you have closed.

###Publish
Saves all of the Segments (if you have any) into one script and places it into your clipboard so you can paste it on whatever forum, file, or website you like.

###Remove Segment
Removes a segment (include) from the project.

###Run
Executes the current Project

###Run As Ansii
Executes the current Project using the Ascii binaries

###Run As U32
Executes the current Project using the U32 binaries

###Run As U64
Executes the current Project using the U64 binaries

###Run As V2
Executes the current Project using the new V2 binaries.  Requires that you make a folder named V2 under the main project folder and download the latest Autohotkey.exe

###Run Comment Block
If you create a comment block with usable code and then Run Comment Block it will run what is inside that comment block

###Run Selected Text
Executes whatever selected text that is in the current Segment.

###Save
Saves all unsaved files (All Projects and Segments are saved as well as backups of previous versions which can be accessed by using the Edit/Restore feature or by navigating to the directory where the Project is stored and then into the Backup directory)

###Set As Default Editor
Sets AHK Studio as the default editor. Requires the script to be ran as administrator.

###Upload
Brings up a version tracking window that allows you to create a changelog that will be automatically uploaded with your script to an FTP server of your choice (FTP server setup can be done in Options/Settings). This screen also has a checkbox for compiling your script and uploading the compiled EXE as well.
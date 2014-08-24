### New Project
This is used to create a new Project.

###New Segment
Creates a new Segment for the current Project (adds an include)

###Remove Current Segment
Removes the current segment (include) that you are working on with the option to remove the file from the computer

###Compile
Compiles the current project and places the exe file in the project directory. If the file upx.exe is in the AHK Studio directory it will also compress it.

###Upload
Brings up a version tracking window that allows you to create a changelog that will be automatically uploaded with your script to an FTP server of your choice (FTP server setup can be done in Options/Settings). This screen also has a checkbox for compiling your script and uploading the compiled EXE as well.

###Check For New Version
Goes out to the web and downloads the latest version information and displays it. There is a button that will download the latest version at the bottom of the window.

###Open
Opens an AHK file for editing.

###Close
Closes the current file.

###Save
Saves all unsaved files (All Projects and Segments are saved as well as backups of previous versions which can be accessed by using the Edit/Restore feature or by navigating to the directory where the Project is stored and then into the Backup directory)

###Open Folder
Opens an explorer window to the folder where the current Project is stored.

###Run
Executes the current Project

###Run Selected Text
Executes whatever selected text that is in the current Segment.

###Export
Compiles all of the Segments of a Project and saves it to a file.

###Run as U64
Executes the current project using the U64 binaries (only appears if the U64 exe exists on the computer)

###Run as U32
Executes the current project using the U64 binaries

###Run as Ansii
Executes the current project using the Ansii binaries

###Full Backup
When you have your Project working properly you can do a Full Backup and it will get rid of all of the backup files that you have made since the last Full Backup.

###Clean Position Data
All of the files you work on have the position of where your cursor is at stored in an xml file in the lib\ directory. As you remove scripts from your computer this data is still stored. Clean position data will look for all of the files that still exist, including segments in those files, and remove the position data for the missing files.

###Publish
Saves all of the Segments (if you have any) into one script and places it into your clipboard so you can paste it on whatever forum, file, or website you like.

###Exit
Exits the program. This saves all of your edited files with the backup scheme that was explained earlier.
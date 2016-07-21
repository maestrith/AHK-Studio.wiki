###New
Creates a new project.
###Open
Opens an AHK file or Project for editing.
###Open Folder
Opens an explorer window to the folder where the current Project is stored.
###Close
Closes the current Project. This will also close the parent project if you are currently in a Segment.
###Close All
Closes all of the open projects.
###Save
Saves all unsaved files. (All Projects and Segments are saved as well as backups of previous versions which can be accessed by using the Edit/Restore feature or by navigating to the directory where the Project is stored and then into the Backup directory)
###Save As
Save the project As a new project. This will leave the old project in tact so you need to delete the old one.
###Export
Compiles all of the Segments of a Project and saves it to a file. (Does not make an EXE, Use Compile for that)
###New Scintilla Window
Creates a new Scintilla edit control.
###Remove Scintilla Window
Removes the current Scintilla control, You must have more than 1 or this will not work.
###New Segment
Creates a new Segment for the current Project (adds an include)
###Rename Current Segment
Rename the current Segment.
###Remove Segment
Removes a segment (include) from the project.
###Upload
Provides a basic FTP setup to upload your Projects.
###Publish
Saves all of the Segments (if you have any) into one script and places it into your clipboard so you can paste it on whatever forum, file, or website you like.
###Delete Project
This will delete the current project, along with all Segments and Backups associated with the Project.
###Previous Scripts
Opens a gui that shows the scripts you have closed.
###Exit
Exits the program. This saves all of your edited files and saves the old version to %A_ScriptDir%\Backup.
###Manage File Types
You can add different file types that AHK Studio can open.  This is done to keep you from accidentally opening media files that could crash Studio.

You can view the change history of a repository through the "Recent Changes" [[/ScreenShots/RecentChangesCommand.png|alt=Recent changes command in main menu]] command in the main menu:

[[/ScreenShots/RecentChangesList.png]]

* For [[stand-alone repositories|Stand-Alone-Repository]] you can see the history since its creation.
* For [[shared repositories|Shared-Repository]] you can see the history of changes downloaded from the server since creating the local repository file.
* The command history is truncated with the configured `MaxHistorySize` value in the `<appsettings/>` section of `SpecLog.exe.config` (default value: 100) 

###Command states for shared repositories
The command log shows the status of a command in regards to its synchronization state with the server:

* __created a command__: local command has not been sent to the server yet
* __uploaded a command__: sent to server, but no feedback from server yet, whether the command has been accepted
* __undone a command__: server has reported that this command conflicted with something on the server already, it had to be undone locally
* __applied your command__: local command that has been confirmed by server
* __applied a remote command__: command from the server thas has been created by another client

<a id="Undo"></a>
###Undo changes
Pressing "Undo" will create an Undo command for the latest __local__ command in the command history, that hasn't been undone yet.
The undo command will be added to the command history, as shown below:

[[/ScreenShots/RecentChangesListUndo.png]]

###Displaying and exporting command details
Clicking on the command title will show the JSON payload of the command:

[[/ScreenShots/RecentChangesCommandPayload.png]]

You can also export the whole command history with payload to a file using the "Export" button in the command history list.
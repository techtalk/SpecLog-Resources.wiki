Shared [[repositories|Repository]] are stored on a [[SpecLog server|Server-Installation-Overview]] and can be accessed and modified by multiple clients at once.

###Creating shared repositories
The following options are available to create a shared repository:
* Select **[[Create repository]]** from the main menu and create a new shared repository
* Select **[[Publish repository]]** from the main menu to publish a [[stand-alone repository]] as a shared repository

###Connecting to shared repositories
To set up the connection to a shared repository:

1. Register the necessary [[user token files|user token file]].
1. Select **[[Connect to shared repository]]** from the main menu.
1. Enter the **Server URL**.
1. Click on **List repositories** to list the repositories on the server.
1. Select the desired repository from the list. A **Repository file name** is suggested automatically. This is the file used to store the local cache of the repository.
1. Click on **Connect**.

Once you have connect to the shared repository, you can connect to the shared repository again by opening the local repository file.

###Synchronization and offline work

When working with a shared repository, the client always keeps a local cached copy of the repository in a repository file (.speclog), that is continuously synchronized with the server. This way the client can also work offline with a shared repository and synchronize the changes later back to the server.

The local repository file contains any unsynchronized updates for the shared repository as well as user defined settings such as the list of opened workspaces or the current position and state of tool widget.

The status of the synchronization is indicated in the lower right corner of the client: [[/ScreenShots/SynchronizationStatus.png|alt=Synchronization status]]

You can explicitly disable and re-enable synchronization by clicking on the synchronization indicator: [[/ScreenShots/SynchronizationStatusNotConnected.png|alt=Synchronization status]]

When the client re-opens a repository file connecting to a shared repository, it will always attempt to reconnect to the server again, regardless of whether the synchronization had been disabled before, or not.

<a id="SynchronizationPerformance"></a>
###Tuning client synchronization performance

When reopening a previously saved repository file, the client will just need to download commands since the last session with the server. In contrast, [[connecting to the shared repository|Connect to shared Repository]] will always download from scratch the whole repository data again from the server.

Therefore, to continue work on a shared repository, the locally saved repository file should be opened on the client, instead of re-connecting to the server again from scratch.

Since [[Version 1.7|New in version 1.7]] SpecLog provides additional optimizations for improving synchronization performance between client and server:

1. The server regularly generates a snapshot of the repository that is used for initializing clients from scratch.
2. The client can request batches of commands to be downloaded from the server. The default batch size is 100, and can be overridden in the `SpecLog.exe.config` file of the client,
using the `CommandBatchSize` setting:


           <appSettings>
                      <add key="CommandBatchSize" value="100"/>              <!-- optional; integer, default: 100   -->
           </appSettings>


###Managing permissions to shared repositories

In order to work with shared repositories, the client needs to

* be a [[registered user on the server|Server-Access-Management]]
* have [[access to the repository|Repository-Access-Management]]
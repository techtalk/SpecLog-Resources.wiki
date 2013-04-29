Shared [[repositories|Repository]] are stored on a [[SpecLog server|Server-Installation-Overview]] and can be modified by multiple clients in parallel.

###Creating shared repositories

A shared repository can be created on the server using the [[Create Repository]] command or by [[publishing|Publish Repository]] a [[stand-alone repository]].

###Connecting to shared repositories

A client can initially connect to a shared repository using the [[Connect to shared Repository]] command. After connecting to the server, the client downloads a local copy of the shared repository.

To reconnect to the shared repository, the client just needs to reopen again the local repository file that was downloaded from the server.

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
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

When the client opens a repository file connecting to a shared repository, it will always attempt to reconnect to the server, regardless of whether the synchronization had been disabled before.

###Managing permissions to shared repositories

In order to work with shared repositories, the client needs to

* be a [[registered user on the server|Server-Access-Management]]
* have [[access to the repository|Repository-Access-Management]]
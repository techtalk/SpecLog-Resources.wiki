SpecLog server stores all repositories in a central SQL server database.

Each client stores a local snapshot with a copy of the repository. However, not all commands received by the server are synchronized with all clients.

###Regular Backups (Disaster Recovery)
You should back up the following regularly:

- **Repository data**: The SQL sever database used by the SpecLog server instance

<!-- Backing up the following files in the server intance's program directory (default: `%programfiles%\TechTalk\SpecLog\Server`) after each change to the configuration is also recommended:-->
It is recommended, to additionally backup the following state after each configuration change from the server instance program directory (default: `%programfiles%\TechTalk\SpecLog\Server`):

- **Server configuration files**: `*.config` files
- **Server binaries**: You can also reinstall by simply copying the files from another installation
- **Server admin token file**: You can also recreate this file using `SpecLog.ServerManager resetadmin` (see [[SpecLog-ServerManager]])
- **User token files**: Back these up as they are created. These files can be also recovered from the server using `SpecLog.UserManager gettoken` (see [[Server-Access-Management]])

You **do not** need to back up the temporary state stored by SpecLog in `%ProgramData%\TechTalk\{SpecLogInstanceName}`, which includes:

- `\Snapshots`: Contains a snapshot cache file for each repository on the server
- `\Plugins`: Contains a local repository for each repository/plugin active on the server

###Restoring the Server
To restore the server:

1. Restore the server binary folder with the configuration files and the server admin token file
2. Restore the SQL server database of the SpecLog server instance
3. Re-initialize the temporary state of the server by executing `SpecLog.ServerManager update` from the server's bin directory. This re-creates the temporary snapshot files for the server and plug-ins enabled on the server.
4. Clients should discard their local repository files after a restore, that were connected to the server, and download a fresh snapshot from the server using the "[[Connect to shared repository]]"Shared-Repository command.

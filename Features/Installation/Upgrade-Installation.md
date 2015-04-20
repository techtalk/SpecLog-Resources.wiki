SpecLog automatically upgrades data from previous versions. The structure of the `.config` files may however change between version, in which case you will need to update the new `.config` file with your settings after upgrading. If this step is required, it will be mentioned in the [[release notes|Previous-Versions]].  

###Upgrading the Client
 
When opening a repository file created in an older version of SpecLog, the client offers to upgrade the repository file. A backup of the original repository file is saved in the same directory with the `.bak` extension.

[[Stand alone repositories|Stand-Alone-repository]] are upgraded by the client. In the case of [[shared repositories|Shared-Repository]], the client attempts to download a new version of the repository from the server. If the server is unreachable or does not match the client version, the shared repository file cannot be upgraded and cannot be opened on the client.
 
 
###Upgrading the Server
 
When upgrading the server:
 
1. Synchronise outstanding changes on the clients:
- Ensure that all outstanding changes are synchronized from the clients to the server **before** upgrading the server. Outstanding changes cannot be synchronized from older clients to the upgraded server!

2. Create a backup of the following:
- The server's database
- The `.config` files from the server directory
- The `admin.sltoken` from the server directory
- Any files you have stored in the server directory (and its sub-directories)
- Local repository files used by plugins (e.g. TFS synchronization). By default, these are located in `%ALLUSERSPROFILE%\TechTalk\SpecLog`

3. Install the new SpecLog version:
- Stop the server service.
- Install the new SpecLog release on the server.
(Or just copy the contents of the server directory from a machine where you installed the new release into the directory where you run the service from on the server. In this it is recommended to clear the target directory before copying the new release files into it.)

4) Update the config files:
- Most of the time, you will only need to copy your config files from the previous release (backed up in step 2) back to the server directory.
- If the file structure has changed, you need to tranfer your previous settings (database connection string, server URL) to the new config files.

5) Migrate the database:
- Use SpecLog.ServerManager to upgrade the server database to the schema of the new SpecLog release:
`>SpecLog.ServerManager.exe upgrade`
- The upgrade also migrates any local repository files used by server plugins located in the configured directory (default:`%ALLUSERSPROFILE%\TechTalk\SpecLog`)

6) You also  need to upgrade all your SpecLog clients before connecting to the upgraded server (see above).

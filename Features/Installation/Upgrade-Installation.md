SpecLog automatically upgrades data from previous versions.

Depending on the changes in the new version, there might be some new concepts to be considered before upgrading:  

* Upgrade from v1.0.x to v1.1.x  
  * [[Repository access permissions|Repository-Access-Management]] have been introduced. When upgrading a server, all existing [["regular" server users|Server-Access-Management]] are granted "regular" role on each repository.
  * The `.config` file structure for the server has changed. It is necessary to merge the previous server configuration into the new config files (update server URL and database connection strings).
  

###Upgrading the client
 
Newer clients will detect older repository files when opening and offer to upgrade the repository file.  
 
The original repository file is saved as a backup copy (`.bak`) in the same folder and will not be overwritten.

[[Stand alone repositories|Stand-Alone-repository]] are upgraded by the client.

For [[shared repositories|Shared-Repository]], the client downloads a new local repository file cache from the server. If the server is unreachable or does not match the client version, the shared repository file cannot be upgraded and the client fails to open the local repository file.
 
 
###Upgrading the server
 
When upgrading the server, the following steps should be followed:
 
1. Synchronize outstanding changes from the clients 
- Make sure that all outstanding changes are synchronized from the clients to the server, before starting with the upgrade, as outstanding changes cannot be synchronized from older clients to the upgraded server!

2. Backup 
- the database of the server 
- the `.config` files from the server directory 
- the `admin.sltoken` from the server directory
- any other files you might have stored below the server directory 
- local repository files used by plugins (e.g. TFS synchronization): located by default in `%ALLUSERSPROFILE%\TechTalk\SpecLog`

3) Install the new SpecLog version 
- stop the server service 
- install the new SpecLog release 
(Or just copy the contents of the server directory from a machine where you installed the new release into the directory where you run the service from on the server. In this it is recommended to clear the target directory before copying the new release files into it.)

4) Fix the config files 
- Most of the times it is just necessary to copy the config files saved from the previous release (step 2) back to the server directory.
- When the configu file structure has changed, you need to merge your previous server installation settings (database connection string, server URL) to the new config files.

5) Run the database migration 
- Use the SpecLog.ServerManager to upgrade the server database to the schema of the new SpecLog release:  
`>SpecLog.ServerManager.exe upgrade` 
- The upgrade will also migrate any local repository files used by server plugins, that are located in the configured directory (default:`%ALLUSERSPROFILE%\TechTalk\SpecLog`)

6) Upgrade clients and connect to upgraded server
- The SpecLog client(s) also need to be upgraded before connecting to the upgraded server: see previous topic 

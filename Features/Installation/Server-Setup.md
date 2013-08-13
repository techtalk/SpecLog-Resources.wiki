To setup a SpecLog server, you need to initialize the server database and configure a service URL and port where the server should listen for clients.

###Prerequisites

- .NET 4.0 runtime installed on the server machine
- Microsoft SQL Server 2008 accessible from the server machine for hosting repositories

###Setup steps

1. Install SpecLog on the server machine using the [[downloaded installer package|Client-Installation]] with the "SpecLog Server" installer option enabled. Alternatively you can also just copy the files of the `/Server` directory created by the installer on another machine to the desired location on the server (the installer does not update any configuration during installation that would need to be transferred additionally).

2. Initialize SpecLog server database with the [[SpecLog ServerManager]] tool
	- Open a command prompt with administrator permissions
	- Change directory to the SpecLog server folder, e.g.:  
	  `>cd C:\Program Files\TechTalk\SpecLog\Server`  
	- initialize the SpecLog server database with the command line, e.g.:
	
````>SpecLog.ServerManager.exe initialize http://myserver:4242 /connection:"Data Source=MyServer;Initial Catalog=SpecLog;Integrated Security=True"````

  - use `>SpecLog.ServerManager.exe help initialize` for a detailed description of the parameters
  - the `connection:` is specified with [a standard ASP.NET connection string for SQL Server](http://www.connectionstrings.com/sql-server/))  
  - the URL used for initializing the server database (e.g. http://myserver:4242) is the default URL that will be used for clients when trying to authenticate with this server
  - backup the `admin.sltoken` file generated at this step. It is required for [[managing users on the server with SpecLog.UserManager.exe|Server-Access-Management]]

<a id="ServerServiceDBConnection"></a>
3. Set the database connection string in the `SpecLog.Server.exe.config` file, e.g.:

           <connectionStrings>
                      <add name="database" connectionString="Data Source=MyServer;Initial Catalog=SpecLog;Integrated Security=True" />
           </connectionStrings>

<a id="ServerServiceSettings"></a>
4. Configure the desired service connection settings for the SpecLog server service in the `<appSettings/>` element of the `SpecLog.Server.exe.config` file:

           <appSettings>
                      <add key="ServiceUrlPort"  value="4242" />   <!-- Optional: the port on which SpecLog services communicate; default: 4242 -->
                      <add key="SecureUrlSchema" value="false" />  <!-- Optional: whether services use transport level security (SSL); default: false -->
                      <add key="ReducedSecurity" value="false" />  <!-- Optional: whether request and response urls have to match; default: false -->
                      <!-- Optional: the folder for plugin repositories; default: <CommonApplicationData>\TechTalk\SpecLog -->
                      <!-- <add key="PluginRepositoryFolder" value="C:\ProgramData\TechTalk\SpecLog" /> -->
           </appSettings>

5. Refer to [[Secure-Server-Connection]] if you want run the server using SSL/https.

6. Configure the `SpeclogServerUrl` key in the files: `SpecLog.UserManager.exe.config` and `SpecLog.AccessManager.exe.config` according to the `ServiceUrlPort` configured in step 4 and the service URL configured in step 2.

7. The default logging on the server is configured to log events to `%LOCALAPPDATA%\SpecLog\syncservice.log`. If you want to change this (e.g. to use EventLog or to send e-mails) edit the `service.entlib.config` file in the server folder.

8. Test the server installation by running the server service from the console:  
   `>SpecLog.Server.exe /console`

9. Install the SpecLog service component as windows service. The service will be configured by default to run as "Network Service".
	- Open a command prompt (as administrator)
	- Change directory to the SpecLog server folder (e.g.: `C:\Program Files\TechTalk\SpecLog\Server`
	- Run the following command:  
	  `> %SystemRoot%\Microsoft.NET\Framework\v4.0.30319\InstallUtil.exe SpecLog.Server.exe`

10. Review service credentials and start the installed service ("TechTalk SpecLog") from windows service manager.
	- The service user account has to have sufficient permissions to open a TCP port.
	- Depending on the database authentication settings, you might also need to adjust permissions of the service user account for the database.
	- You can also start the service from a command prompt:  
	  `> net start SpecLog`

11. After evaluation: [[install server license key or use per-user licensing|Licensing-And-Evaluation]].

###Running the server without administrative permissions

To allow running the server without administrator permissions, run the following command in an administrator command line (required only once). This will enable the server to run as the selected user's account.  
`> netsh http add urlacl url=http://+:4242/ user=%USERDOMAIN%\%USERNAME%`


###Configuring the server for using https (secure transport protocol)

You can enable a [[secure server connection]] using https for communication between client and server.


###Resetting the admin server token

To [[manage users on the server|Server-Access-Management]], an administrator user token is required (`admin.sltoken`). The first admin user is created when the server database is initialized. If you lose this token, you can re-create a new admin user and token using the [[SpecLog ServerManager]], provided that you have access to the server database:  
`>SpecLog.ServerManager.exe resetadmin http://MyServerURL`

Note that the existing admin user will be overwritten and the previously generated `admin.sltoken` file will become invalid on the server.

###Troubleshooting server setup problems

To analyse problems during setup, it is recommended to run the server first from the console, before running as a service, as all errors are logged to the console then:  
`>SpecLog.Server.exe /console`

Extended logging can be configured in `syncservice.entlib.config` for troubleshooting. For example, with the following configuration changes the server will provide detailed logging into: `%LOCALAPPDATA%\SpecLog\service.log`

* Change `filter="Information"` to `filter="All"`

            <add name="FlatFile TraceListener" fileName="%LOCALAPPDATA%\SpecLog\service.log"
             filter="All"
             rollFileExistsBehavior="Increment" rollInterval="Day" rollSizeKB="1024" traceOutputOptions="None"
             formatter="Text Formatter" header="----------------------------------------" footer="----------------------------------------"
             listenerDataType="Microsoft.Practices.EnterpriseLibrary.Logging.Configuration.RollingFlatFileTraceListenerData, Microsoft.Practices.EnterpriseLibrary.Logging" type="Microsoft.Practices.EnterpriseLibrary.Logging.TraceListeners.RollingFlatFileTraceListener, Microsoft.Practices.EnterpriseLibrary.Logging" />

* Add `<add name="FlatFile TraceListener" />`

            <specialSources>
              <allEvents switchValue="All" name="All Events">
                <listeners>
                  <add name="Console Writer Trace Listener" />
                  <add name="FlatFile TraceListener" />
                  <!-- <add name="Email Trace Listener" />-->
                </listeners>
              </allEvents>

* Add `<add name="FlatFile TraceListener" />`

            <errors switchValue="All" name="Logging Errors &amp; Warnings">
                <listeners>
                    <add name="EventLogListener" />
                    <add name="FlatFile TraceListener" />
                </listeners>
            </errors>

Don't forget to disable extend logging when finishing analysis!


###Server backup and restore
Don't  forget to configure a regular [[Server-Backup]]
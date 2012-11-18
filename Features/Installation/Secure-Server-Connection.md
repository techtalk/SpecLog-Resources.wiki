A secure connection using https can be configured for:

* communication between client and server
* communication between server and tfs work item synchronization (see [[Synchronization-Workitems]])



###Securing communication between client and server over https

Preparation: the following instructions assume that you are familiar with setting up and using the certificate infrastructure of Windows.

#### Step 1: Install certificate on the server that is used for securing the connection
You need to have a valid SSL certificate installed on the SpecLog server machine, to secure communication over https.
It is recommended to use a certificate from a **trusted root certification authority**, so that clients can connect to the server without further configuration.

You can also create your own SSL certificate on the server, using the makecert command:
   `>makecert -r -pe -n "CN=YourServerURL" -b 01/01/2000 -e 01/01/2050 -eku 1.3.6.1.5.5.7.3.1 -ss my -sr localMachine -sky exchange -sp "Microsoft RSA SChannel Cryptographic Provider" -sy 12
   
* Replace `YourServerURL` with the address of the server. E.g. `CN=myspeclogserver.acme.org`

If you create your own certificate, you will also need make sure that the clients connecting to the server trust this self-issued certificate. E.g. by importing the certificate on each client to the "Trusted Root Certification Authorities/Certificates" location of the "Local Computer" certificate store of the client.


#### Step 2: Bind the certificate to the server port
You need to bind the certificate that should be used to the port the server is listening to.

Execute the following command on the server in an elevated rights command window to bind the certificate:
   `>netsh http add sslcert ipport=0.0.0.0:<port number> certhash=<thumbprint> appid={7a429750-90e5-4a04-b6dc-03b3338d7c83}
 
 * Replace `<port number>` with the port, the server is listening to. E.g. `ipport=0.0.0.0:4242'
 * Replace `<thumbprint>` with the thumbprint value of the certificate you are using (step1). E.g. `certhash=810bbbfd1a68f7a27bb0507f29e695ce164a5ca8`
 
 You can list already bound certificates at a given port using the following command:
   `>netsh http show sslcert ipport=0.0.0.0:<port number>
 
 
#### Step 3: Allow port access with the https URI scheme for the service user
The user account under which the server is running needs to be registered for https on the desired port.
This can be the interactive user, when you run the server from the console, or the service user assigned to run the server as a service.

* The following commands need to be executed from an elevated rights command window.
* The following examples assume that you want to register the https transport for port 4242.

To list any existing http reservations on the port, use the following command:
   `>netsh http show urlacl url=http://+:4242/

If there are any existing http reservations for the port, you have to delete them with the following command:
   `>netsh http delete urlacl url=http://+:4242/
   
 To register the port with the correct URI scheme for the server user, use the following command:
    `>netsh http add urlacl url=https://+:4242/ user=<user>
    
 * You need to replace `<user>` with USERDOMAIN\USERNAME, e.g. `user=MyDomain\MyUserName`
 * If you want to register for the current interactive user, you can also use: `user=%USERDOMAIN%\%USERNAME%`
 
 
#### Step 4: Enable transport level security in SpecLog.Server.exe.config
The `SpecLog.Server.exe.config` file has to be modified to enable transport level security over http (https).
 
In the `<services/>` element, you need to comment out all existing `<service/>` elements, that bind to the `basicHttpBinding`:


         <!-- Disable these services for https transport (don't forget to enable the https transport below) -->
         <service name="TechTalk.SpecLog.Server.Services.SynchronizationService">
            <endpoint address="http://localhost:4242/SynchronizationService" binding="basicHttpBinding"
                      bindingConfiguration="BasicHttpBinding_ISynchronizationService"
                      contract="TechTalk.SpecLog.Server.Services.ISynchronizationService" />
        </service>
        <service name="TechTalk.SpecLog.Server.Services.RepositoryManagementService">
            <endpoint address="http://localhost:4242/RepositoryManagementService" binding="basicHttpBinding"
                      bindingConfiguration="BasicHttpBinding_IRepositoryManagementService"
                      contract="TechTalk.SpecLog.Server.Services.IRepositoryManagementService" />
        </service>
        <service name="TechTalk.SpecLog.Server.Services.PluginConfigurationService">
            <endpoint address="http://localhost:4242/PluginConfigurationService" binding="basicHttpBinding"
                      bindingConfiguration="BasicHttpBinding_IPluginConfigurationService"
                      contract="TechTalk.SpecLog.Server.Services.IPluginConfigurationService" />
        </service>
        <service name="TechTalk.SpecLog.Server.Services.UserManagementService">
            <endpoint address="http://localhost:4242/UserManagementService" binding="basicHttpBinding"
                      bindingConfiguration="BasicHttpBinding_IUserManagementService"
                      contract="TechTalk.SpecLog.Server.Services.IUserManagementService" />
        </service>
        <service name="TechTalk.SpecLog.Server.Services.AccessManagementService">
            <endpoint address="http://localhost:4242/AccessManagementService" binding="basicHttpBinding"
                      bindingConfiguration="BasicHttpBinding_IAccessManagementService"
                      contract="TechTalk.SpecLog.Server.Services.IAccessManagementService" />
        </service>

 
Instead you need to enable all existing `<service/>` elements, that bind to the `wsHttpBinding`:

 
        <!-- Enable these services for https transport (don't forget to disable the http transport above) -->
        <service name="TechTalk.SpecLog.Server.Services.SynchronizationService">
            <endpoint address="https://localhost:4242/SynchronizationService" binding="wsHttpBinding"
                      bindingConfiguration="WSHttpBinding_ISynchronizationService"
                      contract="TechTalk.SpecLog.Server.Services.ISynchronizationService" />
        </service>
        <service name="TechTalk.SpecLog.Server.Services.RepositoryManagementService">
            <endpoint address="https://localhost:4242/RepositoryManagementService" binding="wsHttpBinding"
                      bindingConfiguration="WSHttpBinding_IRepositoryManagementService"
                      contract="TechTalk.SpecLog.Server.Services.IRepositoryManagementService" />
        </service>
        <service name="TechTalk.SpecLog.Server.Services.PluginConfigurationService">
            <endpoint address="https://localhost:4242/PluginConfigurationService" binding="wsHttpBinding"
                      bindingConfiguration="WSHttpBinding_IPluginConfigurationService"
                      contract="TechTalk.SpecLog.Server.Services.IPluginConfigurationService" />
        </service>
        <service name="TechTalk.SpecLog.Server.Services.UserManagementService">
            <endpoint address="https://localhost:4242/UserManagementService" binding="wsHttpBinding"
                      bindingConfiguration="WSHttpBinding_IUserManagementService"
                      contract="TechTalk.SpecLog.Server.Services.IUserManagementService" />
        </service>
        <service name="TechTalk.SpecLog.Server.Services.AccessManagementService">
            <endpoint address="https://localhost:4242/AccessManagementService" binding="wsHttpBinding"
                      bindingConfiguration="WSHttpBinding_IAccessManagementService"
                      contract="TechTalk.SpecLog.Server.Services.IAccessManagementService" />
        </service>
            
If you are migrating from a previous SpecLog server version, you need to migrate your existing `SpecLog.Server.exe.config` settings to the new configuration file:

* the database connection string contained in the `<connectionStrings>` elements
* the port number in the `<service>` elements, if you are not using port 4242 (configured by default).


#### Step 5: Enable transport level security for Server Access und Repository Access management client
Don't forget to also update the connection string for any server access and repository access client you are running from the command line:

* [[Server Access Management]] in `SpecLog.UserManager.exe.config`
* [[Repository Access Management]] in `SpecLog.AccessManager.exe.config`

          <appSettings>
              <!-- change the prefix from "http" to "https" to connect with SSL -->
              <add key="SpeclogServerUrl" value="http://localhost:4242"/>
          </appSettings>

###Evaluating SpecLog

The client and the server are fully functional during a 30 days evaluation period, starting with the installation. After the evaluation period expires, you can still open repositories, however the client shuts down after 5 minutes of usage, and server generated licenses will not be valid anymore.

During evaluation, you can only use [[server generated user token files|User-Token-File]] to work with [[shared repositories|Shared-Repository]]. After the server evaluation period has expired,the server cannot host repositories for clients without their own user license anymore.

###License models

There are two options for licensing:
   - clients with their own license can access any server without the server requiring an additional license (per-user licensing)
   - servers with their own license can grant access for up to 100 clients that do not have their own license (per-server licensing)

Per-server and per-user licensing can be combined on a single server.

You can [[purchase licenses|http://www.speclog.net/buy/]] directly through the SpecLog website.

####Client license (per-user licensing)

A client license is installed on the client and allows a single person to use SpecLog on unlimited number of clients and connect to an unlimited number of servers.

The client license is delivered as a license key that is issued to a specific licensee name. Note that the licensee name does not need to match the user name or Email of the server user when registering the user token file for that license on the server.

To install a client license key on the client, make sure that there is no [[user token file]] stored in the clients `%AppData%\SpecLog\Tokens` directory (temporarily move or rename any existing `.sltoken` files). When starting the SpecLog client, the following license key registration dialog appears, where you can fill in license key and licensee name provided when purchasing the SpecLog client license:

[[/ScreenShots/ClientLicenseKeyEntryDialog.png|alt=Client license key entry dialog]]

After successfully registering the license key, the client generates an `.sltoken` file in the `%AppData%\SpecLog\Tokens` which can be also used to [[authenticate the client with a SpecLog server|Server-Access-Management]].


####Server license (per-server licensing)

A server license is installed on the server and allows to share repositories for up to 100 users. Clients connecting to a licensed server do not require a separate client license.

The server license is delivered as a license key that is issued to a specific licensee name.

To install a server license key on the server, use the [[SpecLog ServerManager]] command line tool:  
`>SpecLog.ServerManager.exe help license`

After successfully registering the license key on the server, the server can generate [[user token files|user token file]] to [[license and authenticate clients|Server-Access-Management]].
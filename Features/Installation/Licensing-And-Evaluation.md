
###Evaluating SpecLog

The client and the server are fully functional during a 30-day evaluation period, starting from the date of installation. Once the evaluation period has expired, you can still open repositories, but the client will shut down after 5 minutes of use, and server generated licenses will no longer be valid.

During the evaluation period, you can only use [[server generated user token files|User-Token-File]] to work with [[shared repositories|Shared-Repository]]. Once the server evaluation period has expired, the server can no longer host repositories for clients without their own user license.

###License models

There are two type of licenses available:
   - **Client license:** Clients with their own license can access any server without the server requiring an additional license (per-user licensing)
   - **Server license:** Servers with their own license can grant access to up to a defined number of clients that do not have their own license (per-server licensing).

Server and client licensing can be combined on a single server.

You can [[purchase licenses|http://www.speclog.net/buy/]] directly through the SpecLog website.

####Client license (per-user licensing)

A client license is installed on the client and allows a single person to use SpecLog on an unlimited number of clients and connect to an unlimited number of servers.

The client license is delivered as a license key that is issued to a specific licensee name. Note that the licensee name does not need to match the user name or email address of the server user when registering the license's user token file on the server.

Before installing the client license key on the client, make sure that there is no [[user token file]] stored in the client's `%AppData%\SpecLog\Tokens` directory (temporarily move or rename any existing `.sltoken` files). When starting the SpecLog client, the license key registration dialog is displayed:

[[/ScreenShots/ClientLicenseKeyEntryDialog.png|alt=Client license key entry dialog]]

Enter the name of the licensee in the *Issued to* field and the license key in the *License key* field.

After successfully registering the license key, the client generates an `.sltoken` file in the `%AppData%\SpecLog\Tokens` which can also be used to [[authenticate the client with a SpecLog server|Server-Access-Management]].


####Server license (per-server licensing)

The server license is installed on the server and allows a defined number of users to access repositories on the server without requiring a separate client license.

The server license is delivered as a license key that is issued to a specific licensee name.

To install a server license key on the server, use the [[SpecLog ServerManager]] command line tool:  
`>SpecLog.ServerManager.exe help license`

Once the license key has been registered on the server, the server can generate [[user token files|user token file]] to [[license and authenticate clients|Server-Access-Management]].
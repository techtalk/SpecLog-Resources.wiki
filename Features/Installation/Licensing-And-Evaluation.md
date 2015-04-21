
###Evaluating SpecLog

The evaluation period lasts for 30 days starting from the date of installation. During this period, both the client and server are fully functional, however you can only use [[server generated user token files|User-Token-File]] to work with [[shared repositories|Shared-Repository]]. Once the evaluation period is over, you can still open repositories, but the client will shut down after 5 minutes of use, and server generated licenses are no longer valid.

Once the server evaluation period has expired, the server can only host repositories for clients with their own valid user license. 

###License Models

Two types of SpecLog licenses are available:
   - **Client license:** A client license allows the client to access any server; no server-specific license is required (per-user licensing).
   - **Server license:** A server license allows you to grant access to the server to a specific number of clients; these clients do not require their own license (per-server licensing).

You can thus access the same server using both server and client licenses.

You can [[purchase licenses|http://www.speclog.net/buy/]] directly through the SpecLog website.

####Client License (per-user licensing)

A client license is registered on the client and allows a single person to use SpecLog on any number of clients and to connect to any number of servers.

The client license is delivered as a license key, and is valid for a single person. Note that the licensee name does not need to match the user name or email address of the server user when registering the license's user token file on the server.

####Registering a Client License
To register a client license:

1. Ensure that no [[user token files|user token file]] (`.sltoken` extension) are located in the client's `%AppData%\SpecLog\Tokens` directory. If files are present, move them to another directory.
1. Start the SpecLog client. The license key registration dialog is displayed:
[[/ScreenShots/ClientLicenseKeyEntryDialog.png|alt=Client license key entry dialog]]
1. Enter the name of the licensee in the *Issued to* field and the license key in the *License key* field.
1. Click on *Register*.

After successfully registering the license key, the client generates an `.sltoken` file in the `%AppData%\SpecLog\Tokens` directory, which can be used to [[authenticate the client with a SpecLog server|Server-Access-Management]].

####Server License (per-server licensing)

The server license is installed on the server and allows a certain number of users to access repositories on the server without requiring a separate client license. The server license is delivered as a license key issued to a specific licensee.

To install a server license key on the server, use the [[SpecLog ServerManager]] command line tool:  
`>SpecLog.ServerManager.exe help license`

Once the license key has been registered on the server, the server can generate [[user token files|user token file]] to [[license and authenticate clients|Server-Access-Management]].

The following section contains some recommendations for operating a SpecLog server.

###General
The SpecLog server should run on a well-maintained and well-monitored server machine.
While the server can be run from a console, it is recommended to run the server as a service production usage.

###Backup
A regular backup of important system state should be setup. See [[Server-Backup]] for further information.

###Logging and Monitoring
Logging of warnings and errors can be configured in `service.entlib.config` to help detecting problems during operation.
E.g. warnings and errors logged to the eventlog, and additionally errors are sent to an administrator Email.

Also note, that the default configured error report Email is `speclog-support@techtalk.at`.

###User access management:
At least one administrator should be designated to [[create/disable users on the server|Server-Access-Management]]. [[Access permissions for individual repositories|Repository-Access-Management]] can be managed by the users themselves.

###Upgrading the server
Most of the time, newer releases of SpecLog require upgrading both client and server.
In that case, it is important that all clients sync their changes to the server *before* upgrading the server, 
as old clients cannot sync pending changes to a newer server (these changes are basically lost then).

The [[release notes|Previous-Versions]] usually mention when a new release requires upgrading clients and server, and also describes also how to perform an upgrade.


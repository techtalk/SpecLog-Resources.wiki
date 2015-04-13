
The following contains some recommendations for operating a SpecLog server.

###General
The SpecLog server should run on a well-maintained and well-monitored server machine.
While the server can be run from a console, it is recommended to run the server as a service production usage.

###Backup
Ensure that you configure regular backups of important system states (see [[Server-Backup]]).

###Logging and Monitoring
Logging of warnings and errors can be configured in `service.entlib.config` to help detect problems during operation. For example, you can define that warnings and errors are both logged in the event log, while errors are also sent to your administrator's e-mail address.

The default e-mail address for error reports is `speclog-support@techtalk.at`.

###User Access Management:
At least one administrator should be designated to [[create/disable users on the server|Server-Access-Management]]. [[Access permissions for individual repositories|Repository-Access-Management]] can be managed by users themselves.

###Upgrading the server
New releases of SpecLog generally require that both clients and the server are updated. *Before updating the server*, ensure that all clients synchronise their changes with the server. Old clients cannot synchronise pending changes with a more recent server version (these changes are basically lost then).

Refer to the version's [[release notes|Previous-Versions]] for information on whether a release requires both clients and the server to be updated and details on how to perform the upgrade.


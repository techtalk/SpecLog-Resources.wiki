 Version 1.16.#TODO, released on #TODO
***

New features:

* SpecLog (both the server and the client) is running on .NET 4.5.2
* support for SpecLog server database schema changes without upgrading the SpecLog clients
* synchronize tags between SpecLog and JIRA (bidirectional)
* synchronize tags between SpecLog and TFS (bidirectional)
* synchronize attachments between SpecLog and JIRA (only from SpecLog to Jira)
* new [[tools to check connection issues|Connection-Test-Tools]] with JIRA and TFS  

Bugfixes and small improvements

* Improved general stability of the client
* Improved stability of the Gherkin statistics plugin
* Fixed: "Save as Gherkin" file dialog does not offer file name for the second time
* Fixed: Wheel of death (mouse pointer busy indicator) is shown after creating a new repository in evaluation mode

**Upgrading the server and client**

SpecLog now requires **.NET 4.5.2**


This release requires the server database schema to be upgraded. Please refer to the [[section on upgrading the server|Upgrade-Installation]] for further details.  

However there is no need to upgrade the clients because only the server's database schema was changed.

**Upgrading from older releases than v1.15**:  
Please review all release notes from [[previous releases|Previous-Versions]]!

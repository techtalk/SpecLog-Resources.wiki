Version 1.18.13 released on 19th September 2016

***
##New features
* Version 3 of the [[TFS synchronisation plugin|SpecLog.TFSPlugin.V3]]  
  **IMPORTANT:** Before enabling V3 of the plugin, read the section on [[migrating to V3|Migrating-to-SpecLog.TFSPlugin.V3-from-Earlier-Plugin-Versions]], as it contains important information on upgrading your repositories. Also refer to the [[known limitations|https://github.com/techtalk/SpecLog-Resources/wiki/SpecLog.TFSPlugin.V3#limitations]] for information on features in earlier version of the plugin that are unsupported by V3 before upgrading.

##Improvements
* When closing the detailed view of a card, the card remains selected on the workspace
* "Gaspar Nagy" is no longer the prolific author behind all SpecLog-generated Word files

[comment]: # (REMOVED, as does not take effect with this version yet* The .config files in the installer no longer overwritten existing files, but are installed with the .sample ending instead)


##Bug fixes
* Duplicate IDs (e.g. "US2 (2)") are no longer assigned to new requirements
* Copying text containing SpecLog links no longer adds XML tags to acceptance criteria
* Acceptance criteria no longer sometimes get cluttered with FlowDocument markup
* SpecLog now opens on the same screen as in the last session when using multiple monitors


##Upgrading the Server and Client

Both the client and server components have been updated in 1.18. However, you do not need to upgrade both the server and client at once. V 1.17 clients can connect to V 1.18 servers, and V 1.18 clients can connect to V 1.17 servers. Refer to the section on [[upgrading SpecLog|Upgrade-Installation]] for further details on how to upgrade.

##Upgrading from older releases than v1.17 
Please review all release notes from [[previous releases|Previous-Versions]]!

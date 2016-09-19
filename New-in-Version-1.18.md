Version 1.18.x released on Xth August 2016

***
##New features
* Version 3 of the [[TFS synchronisation plugin|SpecLog.TFSPlugin.V3]]

##Improvements
* When closing the detailed view of a card, the card remains selected on the workspace
* "Gaspar Nagy" is no longer the prolific author behind all SpecLog-generated Word files
* The .config files in the installer no longer overwritten existing files, but are installed with the .sample ending instead 

##Bug fixes
* Duplicate IDs (e.g. "US2 (2)") are no longer assigned to new requirements
* Copying text containing SpecLog links no longer adds XML tags to acceptance criteria
* Acceptance criteria no longer sometimes get cluttered with FlowDocument markup
* SpecLog now opens on the same screen as in the last session when using multiple monitors


##Upgrading the Server and Client

XXX STATUS? XXX
Both the client and server components have been updated in 1.18. This release requires the server database schema to be upgraded. Please refer to the section on [[upgrading SpecLog|Upgrade-Installation]] for further details.

##Upgrading from older releases than v1.17 
Please review all release notes from [[previous releases|Previous-Versions]]!

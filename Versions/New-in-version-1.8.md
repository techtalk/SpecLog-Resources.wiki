Version 1.8.103, released on 23rd of July 2013
***

New features:

* Export requirements to searchable HTML (US557, US570, US575, US559, US584)
* Show total number and number of found requirements with estimate sum on workspace, in requirements tool widget and in search list (US548, US54, US331)
* See actual user in TFS who modified requirement in SpecLog (Impersonation for TFS synchronization) (US564)
* Search with leading wild card is now possible (US569)
* Performance improvements for server command history (US573)
* Updates to the same requirement or acceptance criterion are merged to the same TFS command (US541)
* Warning when opening a client with a shared repository (US562)
* Links to requirements in Word Export can now be navigated 
* Different indicator for server connection error and synchronization error

Bugfixes

* Health monitoring and error resolution for SpecLog server plugins
* Improvements in robustness of TFS synchronization plugin
* Maximum length for requirement fields is now enforced also in the UI
* Repositories with "-" in the name can now be managed with SpecLog.AccessManager
* Correct rendering of line-breaks in description synchronized to TFS work items
* New acceptance criteria added with __Ctrl-N__ after current when cursor is positioned in acceptance criterion body
* Search filter in requirements tool widget is preserved when switching tabs
* Formatting of acceptance criteria was broken when copying them to another requirement
* Card prefix was not kept when adding a new requirement template
* Various other usability fixes

**Database schema changed:**
This release requires the server database schema to be upgraded. Please refer to the [[upgrading the server section|Upgrade-Installation]] for further details.  
Please note that you need to upgrade server and client: version 1.7 clients are NOT able to connect to version 1.6   servers and vice-versa.  

**Upgrading from older releases than v1.7**: 
Please review all release notes from [[previous releases|Previous-Versions]]!
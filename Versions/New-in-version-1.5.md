Version 1.5.58 , released on 19th of November 2012
Version 1.5.1000 , released on 3rd of January 2013 (bugfixes for TFS integration)
***

New features:

* [[Secure server connection]] for communication over https between client-server and server-tfs.
* [[Re-synchronize all existing requirements to work-items|Synchronization-Workitems#wiki-ReSyncWorkItems]]
* [[High contrast display|Navigator-Tool-Widget#wiki-HighContrast]] for displaying on low contrast devices like a video beamer
* Filtering for Gherkin tags is now possible in [[Gherkin attached to requirements.|Gherkin-Attachments-For-Acceptance-Criteria#wiki-FilterGherkinFiles]].
* We have switched to the native .NET Lucene engine and improved performance of the search.
* Link [[Gherkin statistics from a SpecRun server|Gherkin-stats-plugin]] (experimental)

This version requires the server database schema to be upgraded. Please refer to the [[upgrading the server section|Upgrade-Installation]] for further details.  
Please note that you need to upgrade server and client: version 1.5 clients are NOT able to connect to version 1.4 servers and vice-versa.  

**Configuration files changed**: the configuration files of the server have been restructured with this release.
If you want to migrate configurations from previous server releases, please review the structure of the new config files.
Specifically the file `service.entlib.config` needs to updated according to the new structure. Other config file structures are backwards compatible with previous releases.
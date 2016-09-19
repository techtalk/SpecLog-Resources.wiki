When installing the SpecLog server, two command line tools are installed that you can use to test your connection to TFS and JIRA. These tools are located in the *\Server\Plugins* directory of your SpecLog installation (by default, *c:\Program Files (x86)\TechTalk\SpecLog\Server\Plugins*):
* **SpecLog.TfsPlugin.Console.exe** or **SpecLog.TfsPlugin.TestClient.exe<sup>*</sup>:** Tests your TFS connection  
  <sup>*</sup><i>As of version 1.18, `SpecLog.TfsPlugin.TestClient.exe` has been replaced by `SpecLog.TfsPlugin.Console.exe`</i>.
* **SpecLog.JiraPluginV2.TestClient.exe:** Test your JIRA connection

The connection tool outputs a log file called `TFS.log`, provided the user running the tool has write access to the directory. As the default location is in `Program Files (x86)`, this means that you need to start a command prompt with administrator privileges or move the tool to a directory where you have write access to generate the log file.

# Parameters

To display help on the command line tool, run the corresponding tool from the command line using the `help` option, e.g. (for the TFS tool):  
`>SpecLog.TfsPlugin.Console.exe help`

##TFS Options

###Testing Your Connection
`SpecLog.TfsPlugin.Console.exe testconnection` and `SpecLog.TfsPlugin.TestClient.exe` (legacy) support the following parameters:

* `<tfsURL>` (**required**): The URL of your TFS server, e.g. `https://tfs.location/tfs`
* `/userName:<user>`: The name of the user to test the connection with. If not specified, the current Windows user is used.
* `/userDomain:<domain>`: The user's domain.
* `/password:<password>`: The user's password.

**Example:**
`SpecLog.TfsPlugin.Console.exe https://MyTFS.location/tfs /username:John /userDomain:DOMAIN /password:P@55w0rD1234`

###Migrating to V3 of the TFS Plugin
Use `SpecLog.TfsPlugin.Console.exe prepareforv3` to migrate your repository to V3 of the TFS plugin if you have been using an earlier version of the plugin. For more details see [[Migrating to SpecLog.TFSPlugin.V3 from Earlier Plugin Versions]].

###Removing the Synchronisation Status
Use `SpecLog.TfsPlugin.Console.exe removesyncstate` to remove the synchronisation state created with the `prepareforv3` option. For more details see [[Migrating to SpecLog.TFSPlugin.V3 from Earlier Plugin Versions]]

###Listing Synchronisation Errors
Use `SpecLog.TfsPlugin.Console.exe listsyncerrors` to display synchronisation errors. The following optional parameters are supported:  
* `/repositoryName:Name`: The name of the SpecLog repository to monitory. If no repository is specified, all repositories using the V3 plugin are monitored.
* `/connection:Connection`: The SpecLog server database connection string. If not specified, the tool uses the previously configured "database" connection string, i.e. "Server=.;Database=Speclog;Trusted_Connection=True".
* `/minFailureCount:X`: The minimum number of synchronisation errors required before a problem is listed. The default is 5.

If you are encountering synchronisation errors, these can often be solved by making a minimal change to the requirement causing the problem, for example by adding a space (which you can later remove).

##JIRA Test Parameters
`SpecLog.JiraPluginV2.TestClient.exe` supports the following parameters:

* `<jiraURL>` (**required**): The URL of your JIRA server, e.g. `https://MySite.atlassian.net`
* `<projectCode>` (**required**): The JIRA project's code.
* `<userName>` (**required**): The name of the user to test the connection with.
* `<password>` (**required**): The user's password.
* `/issueType:<issue>`: The name of the issue type in JIRA that SpecLog entries are synchronised with. The default value is `UserStory`.

**Example:**
`SpecLog.JiraPluginV2.TestClient.exe https://MySite.tlassian.net MyCode John P@55w0rD1234`
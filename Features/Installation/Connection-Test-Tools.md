When installing the SpecLog server, two command line tools are installed that you can use to troubleshoot connection issues with TFS and JIRA. These tools are located in the *\Server\Plugins* directory of your SpecLog installation (by default, *c:\Program Files (x86)\TechTalk\SpecLog\Server\Plugins*):
* **SpecLog.TfsPlugin.TestClient.exe:** Tests your TFS connection
* **SpecLog.JiraPluginV2.TestClient.exe:** Test your JIRA connection

To display help on the command line tool, run the corresponding tool from the command line using the `help` option, e.g. (for the TFS tool):  
`>SpecLog.TfsPlugin.TestClient.exe help`
Before configuring the synchronisation plugin for Visual Studio online, you need to enable alternate credentials for your Visual Studio online account:

1. Select **My security** from the accounts control panel:  
  [[/ScreenShots/TFS_Service_MyProfile.png]]  
  XXX SCREENSHOT? IS THIS OUTDATED? XXX
1. Select **Enable alternate credentials** on the **Alternate authentication credentials** tab:  
  [[/ScreenShots/TFS_Service_EnableAlternateCredentialsDialog.png]]  
  XXX SCREENSHOT? IS THIS OUTDATED? XXX
1. Specify a password for the alternate credentials  
  [[/ScreenShots/TFS_Service_SetAlternateCredentialsDialog.png]]  
  XXX SCREENSHOT? IS THIS OUTDATED? XXX

To configure the plugin for Visual Studio Online:

* **TFS URL**: The name of the VSTS account subscription (this should be: `https://<YourAccountName>.visualstudio.com` 
* **Project**: The name of the team project, as created under this account
* **TFS User**:  Click on the **Change** button to enter the TFS user name and password used by the plugin to connect to TFS:  
	* **User name**: The user name that VSTS alternate authentication is enabled for (this is usually an email address, e.g. `test.user999@outlook.com`)
	* **Domain**: Leave this field empty
	* **Password**: The password you specified in the alternate credentials
	* **Confirm password**: Enter the password here a second time to confirm it
* **Enable Impersonation**: This option is not supported in VSTS
* **Polling interval**: The interval in minutes used by the plugin to synchronise changes between TFS and SpecLog (in both directions).
* **Enable back-synchronisation from TFS**: Enable this option to synchronise changes made in TFS to linked work items back to SpecLog.
* **Polled area paths**: Enter the TFS paths to poll for changes here (comma separated).	
* **New card mapping**: Select the desired template from the drop-down list and click on **Add** to define a new card mapping (XXX LINK XXX)
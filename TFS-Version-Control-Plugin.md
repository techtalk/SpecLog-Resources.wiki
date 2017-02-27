The TFS Version Control Plugin allows you to synchronise Gherkin files with TFS Version Control. Note that V2 of the TFS synchronisation plugin handles TFS Version Control synchronisation, however V3 of the TFS synchronisation plugin does not include this feature. 

**Note:** If you are using [[V1 or V2|Synchronization-Workitems-TFS]] of the TFS synchronisation plugin, the TFS plugin takes care of synchronising Gherkin files with TFS Version Control. If you are using git source control with TFS, use the [[SpecLog.GitPlugin|Synchronization-Gherkin-Git]] instead.

##Configuring the Plugin
To configure the Version Control plugin:

1. Select **Manage repositories** form the menu.
1. Select the **Server URL** and click on **Connect**
1. Click on the small arrow next to the desired repository and select **Configure plugins**.
1. Locate SpecLog.TfsGherkinSyncPlugin in the list. Click on the small arrow on the right and select **Configure**. 
1. The following screen is displayed:  
  [[ScreenShots/TFS_Gherkin_sync.png]]
1. Activate the **Enable plugin** check box.
1. Enter the **TFS URL**. This is the name of the TFS collection where the project is hosted (the default collection name in TFS is: https://<YourTFSServerName>/tfs/DefaultCollection)
1. Click on **Change** next to TFS User and enter the credentials used by the plugin to connect to TFS. In most cases, you should use the same settings as defined in the [[TFS synchronisation plugin|Synchronization-Workitems-TFS]] depending on whether you are using the [[on-premise version of TFS|Synchronization-Workitems-TFS#configuration-parameters-step-5-when-using-tfs-on-premise]] or [[Visual Studio Online|Synchronization-Workitems-TFS#configuration-parameters-step-5-for-synchronising-with-visual-studio-online-tfs-server-visualstudiocom]].
1. Enter the **Polling interval** in minutes. The polling interval determines the frequency with which the Gherkin files are checked for updates and synchronised.
1. Click on **Save**.

##Adding Gherkin Files
When [[adding Gherkin files to requirements|Gherkin-Attachments-For-Acceptance-Criteria]], select **TFS Sync Provider (TFS Gherkin Sync)** from the drop-down menu.
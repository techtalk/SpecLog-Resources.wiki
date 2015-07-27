Cloning a [[shared-repository]] means disconnecting it from the server and transforming it back into a [[stand-alone repository]]

1. Select the [[/ScreenShots/MainMenuRepositorySettings.png]] command on the client:

[[/ScreenShots/RepositorySettingsDialog.png]] 

2. Select "Clone as standalone: Save As ..." from the dialog:

[[/ScreenShots/SaveAsStandaloneRepositoryDialog.png]] 

### Preserving or changing the Ids of a repository (Option: Keep identifiers)

Every repository has a unique Id. If you select the option "Keep identifiers", then the Ids of all requirements in the repository are kept when cloning.
Otherwise new Ids are generated in the cloned repository.

The Ids of the requirements are used for synchronizing with external work item tracking systems (e.g. TFS work items).

* Default: Leave ___"Keep identifiers" unchecked___, when you want to publish the cloned repository again, __keeping the original repository in parallel on the same server__.
Existing links to an external work item tracking system will be lost in the cloned repository. When you resynchronize the repository to an external work item tracking system, 
new work items will be created for each requirement in the repository.

* ___Check "Keep identifiers"___, when you want to publish the cloned repository again, __replacing the original repository on the same server__.
Keeping the Ids will retain existing links of the requirements to external work item tracking systems.
You can only publish the cloned repository again on the same server after deleting the original one.
Clients will also need to download a fresh copy of the server repository again, after re-publishing the cloned repository.
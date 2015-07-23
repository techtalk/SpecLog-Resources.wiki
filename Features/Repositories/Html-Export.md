You can export your requirements in SpecLog to a single HTML file containing all data as JSON. You can view and navigate between requirements in the HTML output. The HTML output is similar to the following:

[[/ScreenShots/HTMLExportResult.png]]

###Browsing Requirements

The requirement list on the left hand-side has the same structure as the [[hierarchical view in the requirements tool widget|Requirements-Tool-Widget#wiki-HierarchicalDisplay]].
If you uncheck **Show relations** at the top of the list, requirements are no longer structure hierarchically but displayed as a flat list.

Click on the arrows at the top of the page above the requirement's details to expand or contract the requirements list. 

###Searching for Requirements

Enter a search term in the search field above the list of requirements to search for a matching requirement. The search returns those requirements where your search term is entered in the requirement fields or acceptance criteria. The search does not currently return hits for the search term in Gherkin files.

<a id="DirectLinking"></a>
###Linking to Requirements from Elsewhere

You can access the requirements in your HTML export using their URLs; the final part of the URL corresponds to the requirement's ID (`#{RequirementId}`). For example, the following link references User Story 3 (*US3*): `http://myserver/Bookshop.html#US3`


###Gherkin export
Gherkin files attached to requirements are included in the HTML export.

<a id="ScenarioOutlinePreview"></a>
####Preview of scenario outlines
Gherkin Scenario outlines can be previewed with filled in example rows. Just select the "Preview" cell for one of the example rows to see the scenario filled in with the values:

[[/ScreenShots/GherkinScenarioOutlinePreviewHtml.png]]

###Manual requirement export

You can trigger the export from the main menu: "Export to HTML"

[[/ScreenShots/MainMenuHTMLExport.png]]

In the HTML export dialog you need to configure which requirements should be exported and whether to include detailsf.

[[/ScreenShots/HTMLExportDialog.png]]

You can select, which requirements should be exported into the Word document:

* All requirements: exports all requirements existing in the repository
* Active workspace: exports all requirements that are mapped on the workspace in the current tab (only available if the currently displayed tab is a [[Workspace]])
* Active list: exports all requirements of the search list displayed in the current tab (only available if the currently displayed tab is a [[Search List]])
* Search result: exports all requirements that are currently displayed in the [[Requirements Tool Widget]]

If you select "Include Acceptance Criteria", requirements details such as acceptance criteria and images will exported as well.
(Note: linked Gherkin will be exported in an upcoming release)

<a id="PeriodicExport"></a>
###Periodic requirement export from the server

The SpecLog server can periodically export the current version of the repository as Html.
This allows to offer a read-only version of the repository to users not using the SpecLog client (e.g. through a web server).
The export is performed through a plugin, that runs on the SpecLog server.

To configure and enable the plugin:

1. Open [[/ScreenShots/ManageRepositoriesCommand.png]] from the main menu and connect to the server hosting the repository that you want to publish
2. Select "Configure plugins" for the desired repository

[[/ScreenShots/ManageRepositoriesConfigurePlugins.png]]

3. Select "Configure" for the `SpecLog.HtmlExportPlugin`

[[/ScreenShots/ManageRepositoriesPluginConfigurationHtml.png]]

4. Configure the output folder for the export and the interval (in minutes), and enable the plugin.

[[/ScreenShots/HtmlExportPluginConfiguration.png]]

Note that the SpecLog service user account requires access permissions (NTFS, file sharing) to be able to write to the specified output folder.

###Searching in exported requirements

You can full text search in the requirement titles and other fields (Actor, Goal, Value, Title, Acceptance Criteria).
Requirements that match in the title are displayed first in the result list, with the matching part highlighted. Other matching requirements are listed below.

###Customizing Html export

Currently there is no possibility for customizing the Html export. However, we've published the source code of the Html export plugin in a tutorial for developing custom SpecLog plugins:
The [tutorial is published on GitHub](https://github.com/techtalk/SpecLog-Resources-PluginSample), consisting of a step-by-step description as well as git repository, that contains individual commits for each step.


###Further evolution of this feature

This feature will be further evolved in the next releases:

* Workspaces will be visualized in the HTML
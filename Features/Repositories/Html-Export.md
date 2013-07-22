In SpecLog you can export requirements into a single HTML file, that contains all data serialized as JSON. The generated HTML allows to display and navigate the exported requirements.

The requirement list on the left hand-side can be fully/partly hidden using the arrows in the upper left corner of the requirement detail. When the requirement list is fully expanded, you can full text search in the requirements list.

[[/ScreenShots/HTMLExportResult.png]]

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


###Further evolution of this feature

This feature will be further evolved in the next releases:
* Gherkin files attached to a requirement will be exported as well
* HTML generation will be able to be triggered centrally for providing an always up-to-date read-only HTML repository to users without the SpecLog client
* Requirement list on the left side will show requirement hierarchies in a tree view
In SpecLog you can export requirements into Word documents.

You can select whether the  export should include requirement details, such as:

* Acceptance criteria
* Attached images
* Attached Gherkin files

The export is based on a Word template document, that you can customize: [[Customizing Word Export]]

You can trigger the export from the main menu: "Export to Word"

[[ScreenShots/MainMenuWordExport.png]]

In the Word export dialog you need to configure which requirements should be exported, whether to include details and what Word template to use.

[[ScreenShots/WordExport.png]]

You can select, which requirements should be exported into the Word document:

* All requirements: exports all requirements existing in the repository
* Active workspace: exports all requirements from the workspace that is displayed in the current [[Tab]] (only available if the currently displayed tab is a [[Workspace]])
* Active list: exports all requirements of the search list displayed in the current tab (only available if the currently displayed tab is a [[Search List]])
* Search result: exports all requirements that are currently displayed in the [[Requirements Tool Widget]]

If you select "Include Acceptance Criteria", requirements details such as acceptance criteria, images and linked Gherkin will exported as well.

"Template file" selects which Word template document should be used to generate the export (see [[Customizing Word Export]]).
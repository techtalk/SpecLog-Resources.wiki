In SpecLog you can import and export requirements from and to Excel.


###Export to Excel

You can start the export from the main menu: "Export to Excel"

[[/ScreenShots/MainMenuExcelExport.png]]

In the Excel export dialog you need to define which requirements should be exported and whether you want to have acceptance criteria exported with the requirements.

[[/ScreenShots/ExcelExport.png]]

You can select, which requirements should be exported into the Excel document:

* All requirements: exports all requirements existing in the repository
* Active workspace: exports all requirements from the workspace that is displayed in the current tab (only available if the currently displayed tab is a [[Workspace]])
* Search result: exports all requirements that are currently displayed in the [[Requirements Tool Widget]]

###Import from Excel

Requirements from Excel can be imported into a new repository.

You can start the import from the main menu: "Create repository from Excel"

[[/ScreenShots/MainMenuExcelImport.png]]

The import format is according to the Excel export format. SpecLog tries to match columns by column name, as used when exporting requirements.

When importing, the following rules are applied:

* requirements with missing or duplicate Ids will get a new id assigned
* requirements of a type not specified in the (default) repository will be assigned the default requirement type of the repository (user story)
In SpecLog you can import and export requirements from and to Excel.
*Currently import is only possible for stand-alone repositories. You can publish a stand-alone repository to a shared repository (after import).*


###Export to Excel

You can start the export from the main menu: "Export to Excel"

[[/ScreenShots/MainMenuExcelExport.png]]

In the Excel export dialog you need to define which requirements should be exported and whether you want to have **acceptance criteria** exported with the requirements.

You can also select to export the **coordinates of requirement cards on each workspace**, which is useful when you want to export workspaces for importing them into another repository with all cards mapped. If you just want to work with the list of requirements in Excel, you probably don't want to include coordinates in the export.

[[/ScreenShots/ExcelExport.png]]

You can select, which requirements should be exported into the Excel document:

* All requirements: exports all requirements existing in the repository
* Active workspace: exports all requirements that are mapped on the workspace in the current tab (only available if the currently displayed tab is a [[Workspace]])
* Active list: exports all requirements of the search list displayed in the current tab (only available if the currently displayed tab is a [[Search List]])
* Search result: exports all requirements that are currently displayed in the [[Requirements Tool Widget]]


<a id="Import"></a>
###Import from Excel

Requirements from Excel can be imported into an existing (empty) repository.
Note that if you use [[customized card templates|Customize-Card-Templates]], the repository you import requirements into needs to provide the same requirement types as those that were exported (otherwise they will become of type default requirement).

When the file imported containts coordinates, the requirements will be mapped accordingly on the workspaces, when importing them.

You can start the import from the main menu: "Import from Excel into repository"

[[/ScreenShots/MainMenuExcelImport.png]]

The import format is according to the Excel export format. SpecLog tries to match columns by column name, as used when exporting requirements.

When importing, the following rules are applied:

* A requirement has to have at least a `Type` or an `ID` value specified. All other values are optional.
* The import worksheet has to have at least a `Type` or an `ID` column. All other columns are optional.
* Requirements with missing or duplicate Ids will get a new Id assigned. You cannot overwrite (update) existing requirements with an import.
* Requirements of a type not specified in the repository will be assigned the default requirement type of the repository. See also [[Customize-Card-Templates]]
* Workspaces already existing in the repository will be renamed: the import does not add requirements to workspaces already existing in the repository. To merge imported workspaces with existing workspaces, first import the workspace and then copy/paste the requirements into one workspace.
You can import and export SpecLog requirements to and from Excel.  
**Note:** It is currently only possible to import Excel files as stand-alone repositories. Once you have imported the file, you can then publish the stand-alone repository as a shared repository.


###Exporting to Excel

To export a repository to an Excel file:

1. Select **Export to Excel** from the menu.  
The **Export to Excel** dialogue is displayed.  
[[/ScreenShots/ExcelExport.png]]
1. Determine which requirements to export:  
  * **All requirements**: Exports all requirements in the repository
  * **Active workspace**: Exports all requirements on the currently active workspace (this option is only available if the current tab contains a [[workspace]])
  * **Active list**: Exports all requirements in the search list displayed in the current tab (this option is only available if the current tab contains a [[search list]])
  * **Search result**: Exports all requirements that are currently displayed in the [[Requirements widget|Requirements Tool Widget]]
1. Enable **Include acceptance criteria** if you also want to export the acceptance criteria defined for the requirements.  
1. Select **Export workspace coordinates** to include the requirement cards' coordinates in the export; this is useful if you want to import the file into another repository while retaining the position of the cards within the workspaces. If you simply want to work with the list of requirements in Excel, don't need to include the coordinates in the export.
1. Click on **Export** to export the Excel file.  
The Excel sheet contains the requirements' ID and type, the values in the 4 card fields (**Title, Actor, Goal, Value**), estimates, tags, information on where the card is located (workspace and coordinates if you chose to export the coordinates), acceptance criteria (AC) and a reference to parent requirements.

<a id="Import"></a>
###Importing from Excel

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
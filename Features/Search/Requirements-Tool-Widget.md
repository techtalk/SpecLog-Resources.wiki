The **Requirements** [[widget|Tool Widget]] provides access to the following functions for to work with [[requirements|Requirement]] in SpecLog:

* Open existing requirements, either by double-clicking or from the requirement's menu
* List and [[filter|Query-Expressions]] existing requirements
* Delete (multiple) existing requirements (use Ctrl and Shift to select multiple requirements)
* Drag (multiple) requirements to a workspace to add them to the workspace
* Drag requirements to the **+NEW REFINEMENT** or **+NEW REQUIREMENT** buttons in the requirement details to define a parent or child relationship with the currently displayed requirement

[[/ScreenShots/RequirementsToolWidgetItemMenu.png]]

### Selecting Multiple Entries
You can also select multiple requirements in **Requirements** widget. Ctrl+Click to select individual requirements. Click on a requirement and then Shift+Click on another requirement to select all requirements between the two:

[[/ScreenShots/RequirementsToolWidgetItemMenuMultipleSelected.png]]

<a id="Filtering"></a>
###Filtering Requirements

The **Requirements** widget displays all requirements in your repository by default. Use the search field  (Ctrl+F) at the top of the widget to filter the list to only include those requirements that match your search term. You can define complex queries using the SpecLog's [[query syntax|Query-Expressions]].

Requirements on the current [[workspace]] and in the **[[Navigator|navigator-tool-widget]]** that match your search search criteria highlighted, whereas those that do not meet your criteria are faded out:

[[/ScreenShots/RequirementsToolWidgetSearch.png]]

The **Requirements** widget displays the total number of requirements and the number of requirements that match your search term as well as the estimates in the footer:

[[/ScreenShots/RequirementsToolWidgetFooter.png]]

###Search Lists

You can also open a dedicated [[Search list]] to search for requirements. A search list displays more detailed information on the requirements that match your search criteria.
To open a search list, select **New List** from the **Requirement** widget's menu:

[[/ScreenShots/RequirementsToolWidgetSearchList.png]]


<a id="HierarchicalDisplay"></a>
###Displaying the Requirement Hierarchy

Select **Show refinement tree** from the **Requirement** widget's menu to display requirements in the **Requirement** widget hierarchically:

[[/ScreenShots/RequirementsToolWidgetHierarchy.png]]

A root node is displayed for various requirement types. The root nodes list all requirements that do not have a parent of the same type. The **All requirement roots** node lists all requirements that do not have a parent.

Click on the small arrows to expand the tree view and drill down the hierarchy.

###Viewing and Editing Requirement Tags

Click on the tag icon ([[/ScreenShots/TagIcon.png]]) to display and edit a requirement's tags:

[[/ScreenShots/RequirementsToolWidgetTags.png]]

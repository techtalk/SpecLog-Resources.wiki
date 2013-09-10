You can use the requirements [[Tool Widget]] to work with [[requirements|Requirement]] in SpecLog:

* list and [[filter|Query-Expressions]] existing requirements
* open existing requirements (through the menu or through double-click)
* delete (multiple) existing requirements
* drag (multiple) requirements to the workspace (drag from tool widget on workspace surface if currently opened tab is a workspace)
* drag requirements as parent or child of another requirement (drag from tool widget to parent or child area of a requirement, if currently opened tab is displaying the details of that requirement)

[[/ScreenShots/RequirementsToolWidgetItemMenu.png]]

You can also select multiple requirements in requirements tool widget (holding shift to select a range or ctrl to select individual requirements):

[[/ScreenShots/RequirementsToolWidgetItemMenuMultipleSelected.png]]

<a id="Filtering"></a>
###Filtering requirements

The requirements tool widget displays all requirements of the repository by default. You can filter the list of displayed requirements by entering a search phrase, that conforms to the [[Lucene query syntax for requirements|Query-Expressions]] (Ctrl-F).

Requirements not matching the search criteria are faded on the [[Workspace]] and in the [[Navigator Tool Widget]]:

[[/ScreenShots/RequirementsToolWidgetSearch.png]]

The requirements tool widget shows the total number of requirements as well as the number of requirements currently listed through the filter expression, together with the estimate sum in the footer:

[[/ScreenShots/RequirementsToolWidgetFooter.png]]

###Search lists

You can also open a dedicated [[Search list]] for requirements through the requirements tool widget with "New List":

[[/ScreenShots/RequirementsToolWidgetSearchList.png]]


<a id="HierarchicalDisplay"></a>
###Hierarchical display

Requirements can be also displayed hierarchically through selecting "Show refinement tree":

[[/ScreenShots/RequirementsToolWidgetHierarchy.png]]

A root node is displayed for [[each requirement type configured for the repository|Customize-Card-Templates]]. The top level of each root node lists all requirements that do not 
have a parent of the same type assigned.

An additional root node _All requirements_ is always displayed. The top level of this root node lists all requirements that do not have parent of any type assigned.

###Editing requirement tags

You can display and edit tags attached to requirements through the requirements tool widget:

[[/ScreenShots/RequirementsToolWidgetTags.png]]

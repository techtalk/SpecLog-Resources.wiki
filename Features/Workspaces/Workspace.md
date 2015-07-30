Workspaces are used to map [[requirements|Requirement]] in a SpecLog [[Repository]] visually, e.g. to create a story map, impact map or feature tree.

Story map on a workspace:

[[/ScreenShots/StoryMapOnWorkspace.png]]

Zoomed out workspace displaying a feature tree:

[[/ScreenShots/FeatureTreeOnWorkspace.png]]

### Navigating on workspaces

Workspaces are of infinite size. To navigate within a workspace:
* Click on a free part of the workspace and drag your mouse while holding down the mouse button.
* Use your mouse wheel to zoom the view. Depending on your [[zoom level|Semantic-zoom-for-workspaces]] different content is displayed in the requirement cards.
* Use the [[Navigator Tool Widget]] to navigate and zoom.

### Managing workspaces (create, open, copy, rename, delete)

Workspaces are listed in the [[Workspaces Tool Widget]], where you can also create, open, copy, rename and delete workspaces.

### Viewing multiple workspaces

A workspace can be opened in a [[Tab]]. You can open multiple workspaces in multiple tabs. Opening or closing workspaces does not affect their state. Changes to workspaces are saved instantly without an explicit save operation.

Requirements are displayed on a workspace with cards. To arrange cards on a workspace, you can either drag existing requirements from the [[Requirements Tool Widget]] or create new requirements with the [[New Requirement Tool Widget]].

<a id="Mapping"></a>
### Mapping requirements on a workspace (story maps, impact maps)

To create a [[story-map]] or impact map, you have to create a workspace and [[map requirements on the workspace|Requirement#wiki-MappingOnWorkspaces]].

The number of requirements mapped on a workspace and their estimate sum is displayed at the top of the workspace.
The workspace also indicates, how many requirements are selected on the workspace.
You can select requirements by Ctrl-clicking them, or dragging a rectangle on the workspace while holding the Ctrl key.

[[/ScreenShots/StoryMapOnWorkspaceWithSelection.png]]

### Managing large maps

If a map gets too large, and [[semantic zoom|semantic-zoom-for-workspaces]] does not provide the necessary overview anymore, you can split it up into multiple maps, having a global higher level map and multiple maps for the details.

To link the higher level map with the detail maps, you can map requirements on the higher level map as well on the detail. In the detail of these requirements you can see then, that there is also another map showing details of this requirement:

[[/ScreenShots/RequirementDetailsShowingMappedWorkspaces.png]]

You can directly navigate to the refinement map from this list of workspaces.

_FeatureMap.Synchronization_ showing the details of synchronization from the feature tree:

[[/ScreenShots/FeatureTreeSubMapOnWorkspace.png]]

###Moving and Copying Requirements Between Workspaces
You can move and copy requirements from one workspace to another. To do so:

1. Open both the source and target workspaces so that they are displayed as a tab at the top of the screen.
1. Select the requirement(s) you want to move or copy on the source workspace. Hold down Ctrl and drag the selection rectangle to select multiple requirements.
1. Drag the requirement(s) to the target workspace's tab at the top of the screen.  
  * Simply release the mouse button when over the target tab to *move* the requirement(s) to the target workspace. The requirements are removed from the source workspace and added to the new workspace.
  * Hold down Ctrl while releasing the mouse button to *copy* the requirement(s) to the target workspace. The requirements are not removed from the source workspace and are added to the new workspace.  
    **Note:** When copying requirement, the same requirement is shared between the workspaces; editing the requirement on one workspace means your changes are applied to all instances of the requirement on all workspaces.
### About Story Maps
SpecLog is specifically supports story maps to structure and evolve your product backlog. Story maps are used to structure your product backlog as a flow of user activities that produces
an output to support a desired outcome:

[[/ScreenShots/StoryMap_Diagram.png]]

Story Mapping is a collaborative technique that is most efficient when carried out face-to-face. SpecLog makes it easy to document your story maps electronically and integrate them within your development process. Story maps help you gain earlier and more meaningful feedback from stakeholders, allowing you to adopt an iterative build-measure-learn approach to product development. Story maps help you to slice and prioritise your product backlog to support the desired flow of user activities at as early a stage as possible, while allowing you to refine it incrementally.

Story mapping workshops are best held using sticky notes and a physical mapping space (a wall or a whiteboard), as maps can grow quite large, while a physical environment fosters collaboration among a group of people.

[[/ScreenShots/StoryMap_Photo.png]]

SpecLog makes it easy to take the physical story map created during a workshop and depict it electronically, while integrating with your ALM cycle.

[[/ScreenShots/StoryMapOnWorkspace.png]]

[[/ScreenShots/StoryMapOnWorkspace2.png]]

For more information on Story Mapping, see [[Jeff Patton's blog|http://www.agileproductdesign.com/presentations/user_story_mapping/index.html]].

[[/ScreenShots/PhotoStoryMapCollaboration.JPG]]



### Pre-defined Requirement Templates
The [[pre-defined card templates|Customize-Card-Templates]] reflect the structure used by story maps:

[[/ScreenShots/NewRequirementToolWidget.png]]

* Deliverable: Scope that produces output to support the desired impact or outcome. This can be a system deliverable or an organisational change.
* User Activity: An activity performed by a user in the context of working with a deliverable towards a specific output, to achieve a desired impact or outcome.
* User Story: System features supporting a specific user activity (user stories, epics, themes, features).


### Building a Story Map
When building a story map in SpecLog based on a story map created physically, the following workflow may prove useful:

1. Start by building the back bone of user activities by dragging a user activity to the workspace:  
  [[/ScreenShots/BuildStoryMapStep1.png]]  
1. Place new user stories below the user activity by pressing Ctrl+N:  
  [[/ScreenShots/BuildStoryMapStep2.png]]
1. Repeat this process with the next user activity by dragging a new new user activity card to the workspace:  
  [[/ScreenShots/BuildStoryMapStep3.png]]

### Slicing Releases
Groups of users stories can be sliced for individual iterations or releases on a story map.

You can define slices in SpecLog in two ways:

1. Place the requirements on separate workspaces (e.g. for a specific sprint). Slices defined using workspaces can be filtered using the `workspaces:` search tag in the **[[Requirements|Requirements-Tool-Widget]]** widget:  
  [[/ScreenShots/StoryMapSliceUsingWorkspaces.png]]  
1. Tag the requirements (e.g. for a specific release or milestone). Slices defined using tags can be filtered using the `tags:` search tag in the **[[Requirements|Requirements-Tool-Widget]]** widget:  
  [[/ScreenShots/StoryMapSliceUsingTags.png]]



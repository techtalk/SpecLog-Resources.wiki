Requirements are represented as cards that can be mapped on [[workspaces|Workspace]] and can be of different types, e.g. user stories, epics, features, themes, goals, ...
To customize what kind of requirements you want to use in SpecLog, use [[Customize Card Templates]].

A requirement can be mapped on multiple (or no) workspaces, and you can map the same requirement mulitple times on the same workspace. When a requirement is mapped on a workspace, it is displayed a card:

[[/ScreenShots/RequirementsMappedOnWorkspace.png]]

A requirements card shows some basic properties of the requirement (id, title, actor, goal, value, estimate) and a relation to other requirements, if relations display is configured to be displayed in the [[Navigator Tool Widget]].

Removing a requirement from a workspace does not delete the requirement. You can delete a requirement from the card menu, or through the requirements tool widget.

The [[Requirements Tool Widget]] list all requirements contained in the [[Repository]].

You can view the details of a requirement in a [[Tab]] by double-clicking on the requirement in the requirements tool widget, on the workspace or by selecting "Details". In the details, you can see:

*  defined [[acceptance criteria|Acceptance Criteria]], [[attached files|File Attachments For Acceptance Criteria]] and [[attached Gherkin feature files|Gherkin-Attachments-For-Acceptance-Criteria]] for the requirement
* on which workspaces the requirements (clicking on the workspace name navigates to the requirement on that workspace)
* tags attached to the requirement
* which refinements and parents are defined

[[/ScreenShots/RequirementDetails.png]]


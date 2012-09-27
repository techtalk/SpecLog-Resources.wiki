Version 1.4.1 , released on 27th of September 2012
***

New features:

* Show on cards mapped on workspace what [[requirement details are defined|Requirement#wiki-RequirementDetailsOnCard]].
* Direct relations of selected requirement(s) are [[highlighted on workspace|Requirement#wiki-HighlightRequirementRelations]]
* Highlight and text color is now supported for editing [[acceptance criteria]]
* SpecLog now locks the repository file while opened, so that no file access conflict with synchronization tools like DropBox occurs.
* Ctrl-F introduced as hotkey to search in various contexts:
    1. [[Filter acceptance criteria|Acceptance-Criteria#wiki-FilterAcceptanceCriteria]] and [[Gherkin|Gherkin-Attachments-For-Acceptance-Criteria#wiki-FilterGherkinFiles]] attached to requirements
    2. Search for requirements in [[requirements tool widget]]
    3. Search for workspaces in [[workspaces tool widget]]
* [[Tool widgets|Tool-Widget]] now have an explicit focus, indicated by a shadow. Also the workspace can have focus. Depending on what has focus, different [[hot-keys]] apply.
* Various bug fixes and improvements. Please [let us know if you find a bug or have a suggestion for improvement](http://www.speclog.net/discuss/).


This version does not require an update of the database schema. We strongly recommend upgrading the server to version 1.4, however clients using version version 1.4 can also access servers running version 1.3.
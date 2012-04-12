You can customize card templates in order to change the appearance of requirements placed on a workspace:

Select "Edit Card Templates" from the [[New Requirement Tool Widget]] or "Card Templates - Edit" from the [[Repository Settings]] dialogue.

The card templates are described in an XML file, where you can define

* what types of requirements can be used in the repository
* appearance of the cards used to display requirements: color, fields displayed on the card, prefixes displayed on the card
* DisplayIdPrefix: must be unique and must consist of letters, e.g. "US" for naming user stories US1, US2, ...
* CardTemplateId: must be unique, if you remove a card template id with existing requirements in the repository, their type will be reset to the first requirement type defined
* Obsolete: to prevent creating new requirements of this type, without deleting existing requirements  or resetting their type
* TFS synchronization settings for synchronizing requirements to work items

[[/ScreenShots/EditCardTemplates.png]]
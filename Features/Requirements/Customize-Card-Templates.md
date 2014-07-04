You can customize card templates in order to change the appearance of requirements placed on a workspace:

Select "Edit Card Templates" from the [[New Requirement Tool Widget]] or "Card Templates - Edit" from the [[Repository Settings]] dialogue.

[[/ScreenShots/EditCardTemplates.png]]

Card templates are described in an XML file, that can be either modified directly, or through the card template editor.

To view or edit the Xml directly, switch to the "XML editor" tab:

[[/ScreenShots/EditCardTemplatesXml.png]]

### Requirement Type

Requirement types are defined with a `<CardTemplate/>` element:

* `ID`: must be unique, if you remove a card template id with existing requirements in the repository, their type will be reset to the first requirement type defined
* `Name`: must be unique, used for displaying the name of the requirement type in various places and referring to the type in import/export
* `DisplayIdPrefix`: must be unique and must consist of letters, used for prefixing requirement Ids e.g. "US" for US1, US2, ...
* `Obsolete`: mark a type as obsolote, when you want to stop adding requirements of this type to the repository, but you don't want to delete/reset existing requirements of this type
* `HeaderField`: requirement field that should be displayed in the card header
* `ColorScheme`: color of the card (Aqua (cyan), Azure (blue), Lavender (light violet), Coral (light red), Gold (bright gold), Sunshine (bright yellow), Spring (green))
* `RefinementType`: when creating a refinement for requirements of this type, the specified type of requirement specified as `RefinementType` will be created. This can be the same type or another type of requirement.

Example:

    <Templates>
        <CardTemplate ID="UserStory" Obsolete="false" Name="User Story" DisplayIdPrefix="US" HeaderField="Goal" ColorScheme="Azure" RefinementType="UserStory">
            ...
        </CardTemplate>
    </Templates>
    
    
### Fields

There is a fixed set of fields that can be used for requirements:
* Title
* Actor
* Goal
* Value

The `<Fields/>` element specifies, which of these fields should be displayed on the card of a given requirement type. Fields are added using the `<Field/>` element:
* **Name**: the field name (Title, Actor, Goal or Value)
* **Prefix**: the prefix that is displayed on the card, before the field value (can be empty)

Example:

    <CardTemplate ...>
        <Fields>
            <Field Name="Actor" Prefix="As a" />
            <Field Name="Goal" Prefix="I want to" />
            <Field Name="Value" Prefix="So that" />
        </Fields>
        ...
    </CardTemplate>
    
### <a id="Synchronization"></a>Synchronization

Cards that should be synchronized to a work item tracking system need to have a `<SynchronisedTo/>` element. You can [[setup different workitem synchronization providers for a shared repository|Synchronization-Workitems]], which are referred to by the `<SynchTarget/>` element. Currently the following synchronization targets are supported out of the box:
* TechTalk.TFSSync
* SpecLog.JiraPlugin

Example:

    <CardTemplate ...>
      ...
        <SynchronisedTo>
            <SynchTarget>TechTalk.TFSSync</SynchTarget>
        </SynchronisedTo>
    </CardTemplate>
    
Please review how to [[setup different workitem synchronization providers for a shared repository|Synchronization-Workitems]] for a complete and up-to-date list of synchronization providers.
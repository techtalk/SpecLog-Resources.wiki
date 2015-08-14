You can customize card templates in order to change the appearance of requirements placed on a workspace. To edit the card templates:

1. Either select **Edit Card Templates** from the **[[New Requirement|New Requirement Tool Widget]]** widget's menu or select **Repository settings** from the main menu and click on the **Edit** button next to **Card templates**.
  The **Edit card templates** dialogue is displayed:  
[[/ScreenShots/EditCardTemplates.png]]  
1. Edit the card templates using either the graphical interface (**Visual editor** tab) or as XML (**XML editor tab**):  
    * **Name:** The name of the requirement. This name is displayed in the **[[New Requirement|New requirement tool widget]]** widget and must be unique.
    * **Obsolete:** This option allows you to remove a requirement type from the **[[New Requirement|New requirement tool widget]]** widget while retaining all existing requirements of that type.
    * **Description:** Description of the requirement.
    * **Color Scheme:** Select the card's colour scheme from the drop-down list.
    * **ID Prefix:** The ID prefix displayed in cards. This ID must be unique, i.e. two card types cannot have the same ID prefix.
    * **Header:** Determines which field's contents is displayed in the card's header. For example, if you select "Goal", the contents of the goal field are displayed in the card's header after the card's ID.
    * **Fields:** This section determines which fields are available in the card and the field prefixes (can be blank).
      * **Goal/Title/Actor/Value:** Enable the check box next to a field to include the field in the requirement card. Click on the grey bar to the left of the field and drag it to the desired position to change the order in which fields are displayed on the card.
      * **Prefix:** Enter a prefix that is displayed at the start of the field here, e.g. "As a" for the **Actor** field.
    * **Refinement:** Determines the child requirement type, i.e. the requirement type that the current requirement is the parent of. When adding a new refinement (either in the [[requirement details|Requirement#requirement-details]] or when pressing Ctrl+N on a workspace) to a requirement, the requirement type entered here is added and linked to the current requirement.
    * **Sync Agents:** Determines which plugins are used to synchronise the requirement with your work item tracking system.
1. Click on **Save** to save your changes.

**Note:** The XML elements used by the XML editor are listed [[below|#XML-Elements]]. Changes made on one tab are automatically updated on the other tab.

## Deleting Card Templates in the Visual Editor
To delete a card template:
1. Switch to the **Visual editor** tab.
1. Click on the red X above the requirement card preview.  
  The requirement type is deleted.
1. If you have removed a card template that is used by existing requirements in your repository, these requirements are change  to the first requirement type in the list.

## Adding Card Templates in the Visual Editor
To add a card template:
1. Switch to the **Visual editor** tab.
1. Scroll to the bottom of the list of card types.
1. Click on **+ ADD CARD TEMPLATE**.
  A new card template is added. Customise the new card template as required.

## Changing the Order of Requirements in the Visual Editor
The order in which requirements are defined determines the order they are displayed in the **New requirements** widget. The first requirement type is treated as the default requirement; the default requirement type is automatically assigned to requirements where the type is otherwise unclear (e.g. when deleting a requirement type, all existing requirements of the type are set to the default requirement type).

To change the order of the requirements:
1. Switch to the **Visual editor** tab.
1. Click on the grey bar to the left of the requirement type you want to move and keep the mouse button pressed.
1. Drag the card up or down to change the card's position in the list and release the mouse button.

## XML Elements

Card templates are stored as an XML file. You can edit the XML directly instead of using the visual card editor on the **XML editor** tab.

[[/ScreenShots/EditCardTemplatesXml.png]]

### Requirement Type

Requirement types are defined within the `<CardTemplate/>` element. This element can contain the following attributes:

* `ID`: Unique card ID
* `Name`: Unique name of the requirement type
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
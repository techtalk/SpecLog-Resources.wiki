<style>
[id^="togList"],                        /* HIDE CHECKBOX */
[id^="togList"] ~ .list,                /* HIDE LIST */
[id^="togList"] + label  span + span,   /* HIDE "Collapse" */
[id^="togList"]:checked + label span{   /* HIDE "Expand" (IF CHECKED) */
  display:none;
}
[id^="togList"]:checked + label span + span{
  display:inline-block;                 /* SHOW "Collapse" (IF CHECKED) */
}
[id^="togList"]:checked ~ .list{
  display:block;                        /* SHOW LIST (IF CHECKED) */
}
</style>



<div class="row">
  <input id="togList1" type="checkbox">
  <label for="togList1">
    <span>Expand</span>
    <span>Collapse</span>
  </label>
  <div class="list">
    <ul>
      <li>Item 1</li>
      <li>Item 2</li>
      <li>Item 3</li>
    </ul>
  </div>
</div>










* [[Home]]
* [[Licensing and Evaluation]]
* [[Installation and Configuration]]
  * [[Client Installation]]
  * [[Server Installation|Server Installation Overview]]
    * [[Server Setup]]
    * [[Server Access Management]]
    * [[Server Backups|Server Backup]]
  * [[User Token Files|User Token File]]  
* [[User Interface]]
  * [[Tool Widgets|Tool Widget]]
    * [[Workspaces|Workspace]]
    * [[Requirements Tool Widget]]
    * [[New Requirement Tool Widget]]
    * [[Navigator|Navigator Tool Widget]]
* [[Getting Started]]
  * [[Creating a Stand-alone Repository|Getting Started - Creating a Stand-alone Repository]]  
  * [[Adding Requirements|Getting Started - Adding Requirements]]  
  * [[Managing Workspaces|Getting Started - Managing Workspaces]]  
  * [[Further Reading|Getting Started - Further Reading]]  
* [[Requirements|Requirement]]
  * [[Adding Requirements|New Requirement Tool Widget]]
  * [[Card Templates|Customize Card Templates]]
* [[Acceptance Criteria]]
  * [[Linking Gherkin files|Gherkin Attachments For Acceptance Criteria]]
* [[Repositories|Repository]]  
  * [[Creating Repositories|Create repository]]  
  * [[Stand-alone Repositories|Stand alone repository]]  
  * [[Shared Repositories|Shared repository]]  
  * [[Repository Access Management]]  
  * [[Repository Settings]]  
  * [[Importing and Exporting Repositories]]
* Synchronisation
  * [[Synchronising GitHub Repositories|Synchronization Gherkin Git]]
  * [[Synchronising Work Items|Synchronization workitems]]  
    * [[JIRA Synchronisation|Synchronization-Workitems-JIRA-V2]]
    * [[TFS Synchronisation|Synchronization-Workitems-TFS]]
  * [[Synchronising with SpecRun|Synchronization SpecRun]]
* Plugins  
  * [[Server Plugins]]  
  * [[Custom Plugins]]  
* Release Notes
  * [[Latest Version (1.17)|New-in-Version-1.17]]
  * [[Previous Versions]]
**Note:** Support for .NET Core is only available from SpecFlow 3 onwards.

Setting up SpecFlow to work with .NET Core projects is different from configuring projects using .NET Framework. For details on configuring SpecFlow for .NET Framework projects, see **XXX HERE XXX**.

## Ensure Your Visual Studio Extension is Up-to-date

The SpecFlow Visual Studio with support for .NET Core is not compatible with versions of SpecFlow prior to 2.3.2. If you have disabled automatic updates for the extension, please enable the automatic updates again to upgrade to the newest version.

To do so:

1. Select Tools | Extensions and Updates from the menu in Visual Studio.
1. Enter “SpecFlow’ in the search field to restrict the entries in the list.
1. Click on the “SpecFlow for Visual Studio” entry and enable the **Automatically update this extension** check box.  
  ![Automatically update this extension](https://specflow.org/wp-content/uploads/2018/10/Disable-Extension-Updates-e1540466494951.png?_t=1540466495)
1. This will prevent newer versions of the extension from being installed automatically. Once you are ready to upgrade to SpecFlow 3, you can enable this option again.


## Configuration

The configuration is no longer in your app.config file. Instead, the unit test provider is now configured using plugins for the desired test frameworks. You will therefore need to add **one** of the following NuGet packages to your project to configure the unit test provider:

* SpecRun.SpecFlow-3.0.0
* SpecFlow.xUnit
* SpecFlow.MsTest
* SpecFlow.NUnit

**Note:/ Make sure you do not add more than one of the unit test plugins to your project. If you do, an error message will be displayed.

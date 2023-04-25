**Note: The PrivilegesDemoter script has only been tested on macOS 10.15 Catalina and newer.**

## Selecting an Install Package

PrivilegesDemoter can be used standalone, or in combination with SAP Privileges, IBM Notifier, Swift Dialog, or Jamf Helper. There are specific packages available for each deployment scenario that include all application dependancies. This allows for easy deployment, but might not be right for every organization. 

Use this matrix to select the package that is most appropriate for your environment:

| | IBM Notifier | Swift Dialog | Jamf Helper OR Silent  |
| --- | --- | --- | --- |
| Standalone | PrivilegesDemoter_IBMNotifier.pkg | PrivilegesDemoter_SwiftDialog.pkg | PrivilegesDemoter.pkg |
| SAP Privileges | PrivilegesDemoter\_SAPPrivileges\_IBMNotifier.pkg | PrivilegesDemoter\_SAPPrivileges\_SwiftDialog.pkg | PrivilegesDemoter\_SAPPrivileges.pkg |

* If you are already managing the deployment of SAP Privileges and one of the available notification agents, you should deploy the plain PrivilegesDemoter package and continue managing application dependancies separately.

* If you are already managing the deployment of SAP Privileges, but _not_ any of the available notification agents, you should deploy the standalone package that matches your intended notification agent (IBM Notifier is recommended).

* If you are already managing the deployment of a notification agent, but _not_ SAP Privileges, you should deploy the PrivilgesDemoter package that includes SAP Privileges.

* If you are currently managing the deployment of neither SAP Privileges, nor a notification agent, you should deploy the PrivilegesDemoter package that includes both SAP Privileges and your preferred notification agent (IBM Notifier is recommended).

## Background Service Management

In macOS 13 Ventura and later users are able to toggle background services (LaunchDaemons) on and off in the System Settings GUI. It is recommended to disable this ability so that the user cannot turn off the demotion reminders.

A Background Service Management profile may be used to disable GUI management of the PrivilegesDemoter LaunchDaemon.


Preference domain: `com.apple.servicemanagement` <br/>
Key: `RuleType` <br/>
Value: `LabelPrefix` <br/>
Key: `RuleValue` <br/>
Value: `blog.mostlymac` <br/>
Available for: `macOS 13 and later`

An example configuration profile is available in the Configuration Profiles folder [here](https://github.com/sgmills/PrivilegesDemoter/blob/develop/Configuration%20Profiles/Example_BackgroundServiceManagement.mobileconfig)

## Configuration

* See the [[Preferences|Preferences]] page for configuration information.

* See the [[Admin Threshold|Admin Threshold]] page for more information about how the reminder threshold is calculated.

* See the [[Demote on Login|Demote on Login]] page for information about how to demote users each time they log in.

* See the [[Jamf Pro Guide|Jamf Pro Guide]] page for information about how to deploy and configure PrivilegesDemoter with Jamf Pro.

* See the [[Standalone Mode|Standalone Mode]] page for information about using PrivilegesDemoter without SAP Privileges.
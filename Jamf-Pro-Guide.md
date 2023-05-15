This guide shows an example of how to deploy and configure PrivilegesDemoter using Jamf Pro. 

This guide shows only one common configuration: PrivilegesDemoter with SAP Privileges and IBM Notifier.

Do not follow this guide exactly, instead, use it as a starting point to consider which settings are right for your environment. 

## Install Policy

Create a policy to install the PrivilegesDemoter package that best fits your environment.

In this example I have configured Jamf Pro to install the package that contains PrivilegesDemoter, SAP Privileges, and IBM Notifier. Additionally, I have configured the policy to add SAP Privileges to the Dock and update inventory. 

<img width="822" alt="policy" src="https://user-images.githubusercontent.com/1520833/234374140-b1ecf60b-f632-4030-b6b4-25bd052e7cc9.png">

## Configuration with JSON Schema

1. Create a Configuration Profile for PrivilegesDemoter. Set it to `Computer Level` and `Install Automatically`

2. Select `Application & Custom Settings` then `External Applications`

3. Add an External Application, and select `Custom Schema` for the Source.

4. Enter `blog.mostlymac.privilegesdemoter` into the Preference Domain field.

5. Click `Add Schema`, then upload or copy and paste the [JSON Schema](https://github.com/sgmills/PrivilegesDemoter/blob/main/JSON%20Schema%20-%20PrivilegesDemoter-3.0.json) into the custom schema text box. Click Save.

6. Configure the settings as needed.
 
    <img width="1194" alt="jsonschema" src="https://user-images.githubusercontent.com/1520833/234374257-fd86dbed-e19d-428c-8c94-0f4c3536e3bd.png">

## Extension Attribute

The following Extension attribute will return the version of PrivilegesDemoter that is installed. It can then be used to determine which machines have PrivilegesDemoter as well as the installed version.

```
#!/bin/sh
#########################################################
# A script to collect the Version of PrivilegesDemoter #
########################################################

version=$( grep Version /usr/local/mostlymac/PrivilegesDemoter.sh | cut -f2 -d ":" )

if [ "$version" ]; then
	RESULT=$version
fi

/bin/echo "<result>${RESULT}</result>"

exit 0
```

## (Optional) Smart Computer Group

Create a Smart Computer Group to detect if PrivilegesDemoter is installed and running. Use the extension attribute created above.

<img width="1018" alt="smartgroup" src="https://user-images.githubusercontent.com/1520833/234374417-5e933b31-ef9e-4e28-b6ab-4acee991883f.png">

## (Optional) Use a Jamf Pro Policy to Trigger Notifications

PrivilegesDemoter can be configured to trigger the notification from a Jamf Pro policy. This mimics the functionality that was present in versions 1 and 2 of the tool. 

If configured this way, the Jamf Pro policy logs will capture all elevation and demotion events in addition to the log file at `/var/log/privileges.log`. Keeping this legacy behavior in-tact can be useful for analyzing how frequently PrivilegesDemoter is being used, without the need to capture local logs from a device or send them to a SIEM server.

1. Upload the [Demote Admin Privileges.sh](https://github.com/sgmills/PrivilegesDemoter/blob/main/Demote%20Admin%20Privileges.sh) script to Jamf Pro.

2. Create a Jamf Pro policy to run `Demote Admin Privileges.sh` with a custom trigger of `privilegesDemote`, set it to `ongoing` and scope it to the appropriate devices. Optionally make it available offline (offline policies will be removed in a future version of Jamf Pro). 
    
    <img width="679" alt="Screen Shot 2021-11-22 at 11 07 31 AM" src="https://user-images.githubusercontent.com/1520833/142895481-f186ac1d-0560-49a8-943d-48bf7d543d5b.png">
    
    Note the default trigger may be overridden with the `jamfProSettings: jamfTrigger` preference key as shown below.
    
	```
	<key>jamfProSettings</key>
	  <dict>
	    <key>jamfTrigger</key>
	    <string>demote-user</string>
	  </dict>
	```
    
3. Set the `jamfProSettings: useJamfPolicy` preference key to `true` as shown below.

    
	```
	<key>jamfProSettings</key>
	  <dict>
	    <key>useJamfPolicy</key>
	    <true/>
	  </dict>
	```
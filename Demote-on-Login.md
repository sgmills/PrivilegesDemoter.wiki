While PrivilegesDemoter can not do so natively (because the script must be run as root), it is possible to demote users during login by utilizing additional tools. This ensures that all users have standard privileges at the beginning of each user session. See below for some options and examples detailing how to accomplish this.

## Jamf Pro Policy (Recommended)

Jamf Pro has the ability to trigger events each time a user logs in using the `Login Events` mechanism.

To enable this, go to `Jamf Pro Settings > Computer Management > Check-In` and ensure that the `Login Events` box is checked, as well as the `Check for policies triggered by login` box.

<img width="650" alt="jamfloginevents" src="https://user-images.githubusercontent.com/1520833/234372799-5482469e-7344-42fa-9d79-cc600b8dce85.png">

Create a new Jamf Pro policy. Set the trigger to `Login`, set the execution frequency to `Ongoing` enter the following command into the field at `Files and Processes > Execute Command`:

`/usr/local/mostlymac/PrivilegesDemoter.sh --demote-silent`

Scope the policy to the appropriate devices.

<img width="749" alt="demoteonloginpolicy" src="https://user-images.githubusercontent.com/1520833/234373230-97dcb7f5-b18d-4bdf-b8fa-930bb7daf594.png">

## Outset Script

Alternatively, [Outset](https://github.com/macadmins/outset) may be used to run `/usr/local/mostlymac/PrivilegesDemoter.sh --demote-silent` as a `login-privileged-every` script.

## LaunchAgent

It is also possible to simply call the PrivilegesCLI with the `--remove` option in a LaunchAgent. 

**Note that this method comes with a few caveats:**

* This method cannot be used with PrivilegesDemoter in standalone mode. It utilizes the PrivilegesCLI so it _only_ works with SAP Privileges installed.
* This method does not have any logic built in. It does not respect the excluded admins key (or any keys) set in the PrivilegesDemoter domain.

A package to install this LaunchAgent is available on the [releases page](https://github.com/sgmills/PrivilegesDemoter/releases). Here are the contents of the plist in that package:

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>AssociatedBundleIdentifiers</key>
	<array>
		<string>corp.sap.privileges</string>
	</array>
	<key>Label</key>
	<string>blog.mostlymac.demoteonlogin</string>
	<key>ProgramArguments</key>
	<array>
		<string>/Applications/Privileges.app/Contents/Resources/PrivilegesCLI</string>
		<string>--remove</string>
	</array>
	<key>RunAtLoad</key>
	<true/>
</dict>
</plist>

```
Preferences are set in the `blog.mostlymac.privilegesdemoter` domain.

**All preferences are only available in v3.0 and later**

### It is recommended to use the [JSON Schema](https://github.com/sgmills/PrivilegesDemoter/blob/main/JSON%20Schema%20-%20PrivilegesDemoter-3.0.json) if you are deploying with Jamf Pro.

### There is an example profile showing all of the following keys located [here](https://github.com/sgmills/PrivilegesDemoter/blob/main/Configuration%20Profiles/Example_PrivilegesDemoter3.mobileconfig)

- [`notificationAgent`](#notificationagent---type-hash-default-value-)
    + [`ibmNotifier`](#ibmnotifier---type-boolean-default-value-false-required-no)
    + [`swiftDialog`](#swiftdialog---type-boolean-default-value-false-required-no)
    + [`disableNotifications`](#disablenotifications---type-boolean-default-value-false-required-no)
- [`ibmNotifierSettings`](#ibmnotifiersettings---type-hash-default-value-)
    + [`notificationSound`](#notificationsound---type-boolean-default-value-true-required-no)
    + [`ibmNotifierPath`](#ibmnotifierpath---type-string-default-value-applicationsibm-notifierapp-required-no)
    + [`ibmNotifierBinary`](#ibmnotifierbinary---type-string-default-value-ibm-notifier-required-no)
- [`helpButton`](#helpbutton---type-hash-default-value-)
    + [`helpButtonStatus`](#helpbuttonstatus---type-boolean-default-value-false-required-no)
    + [`helpButtonType`](#helpbuttontype---type-string-default-value--required-no)
    + [`helpButtonPayload`](#helpbuttonpayload---type-string-default-value--required-no)
- [`jamfProSettings`](#jamfprosettings---type-hash-default-value-)
    + [`useJamfPolicy`](#usejamfpolicy---type-boolean-default-value-false-required-no)
    + [`jamfTrigger`](#jamftrigger---type-string-default-value-privilegesdemote-required-no)
- [`mainText`](#maintext---type-string-default-value--required-no)
- [`excludedAdmins`](#excludedadmins---type-string-default-value--required-no)
- [`reminderThreshold`](#reminderthreshold---type-integer-default-value-15-required-no)
- [`standaloneMode`](#standalonemode---type-boolean-default-value-false-required-no)

---

### `notificationAgent` - Type: `Hash`, Default Value: `{}`

Settings related to the notification agent. **If left un-configured, PrivilegesDemoter will attempt to use Jamf Helper by default.**

Depending on which notification agent you intend to use, certain preferences may be required. See the following table for more information:

|                | IBM Notifier | Swift Dialog | Silent | Jamf Helper |
| --- | --- | --- | --- | --- |
| `notificationAgent` Preference Key | `ibmNotifier: true` | `swiftDialog: true` | `disableNotifications: true` | `[default]` |

---

#### `ibmNotifier` - Type: `Boolean`, Default Value: `False`, Required: `No`

When set to `true` IBM Notifier will be used as the notification agent.

---

#### `swiftDialog` - Type: `Boolean`, Default Value: `False`, Required: `No`

When set to `true` Swift Dialog will be used as the notification agent.

---

#### `jamfHellper` - Type: `Boolean`, Default Value: `False`, Required: `No`

When set to `true` Jamf Helper will be used as the notification agent.

---

#### `disableNotifications` - Type: `Boolean`, Default Value: `False`, Required: `No`

When set to `true` notifications will be disabled. The user will be silently demoted when the reminder threshold is reached. 

---

### `ibmNotifierSettings` - Type: `Hash`, Default Value: `{}`

Settings related to IBM Notifier that are not available with other notification agents.

---

#### `notificationSound` - Type: `Boolean`, Default Value: `True`, Required: `No`

When set to false, the notification will not produce a sound. If set to true, or un-configured IBM Notifier will play a sound when triggered.

---

#### `ibmNotifierPath` - Type: `String`, Default Value: `/Applications/IBM Notifier.app`, Required: `No`

Path to the IBM Notifier application. Only required if you have deployed IBM Notifier outside of the default location at `/Applications/IBM Notifier.app`

---

#### `ibmNotifierBinary` - Type: `String`, Default Value: `IBM Notifier`, Required: `No`

Name of the IBM Notifier binary. Only required if you have [re-branded IBM Notifier](https://github.com/IBM/mac-ibm-notifications/wiki/Rebranding-the-application) with a different binary name.

---

### `helpButton` - Type: `Hash`, Default Value: `{}`

Settings related to the help button. **Only available if the notification agent is set to IBM Notifier or Swift Dialog.**

---

#### `helpButtonStatus` - Type: `Boolean`, Default Value: `False`, Required: `No`

When set to `true` the help button will be enabled.

---

#### `helpButtonType` - Type: `String`, Default Value: `[]`, Required: `No`

May be set to one of the following options:

* `infopopup` shows an info pop-up with the text defined in the `helpButtonPayload` key
* `link` triggers the url defined in the `helpButtonPayload` key

---

#### `helpButtonPayload` - Type: `String`, Default Value: `[]`, Required: `No`

Either a URL for `link` type or text for `infopopup` type, as defined by the `helpButtonType` key.

---

### `jamfProSettings` - Type: `Hash`, Default Value: `{}`

Settings for triggering the reminder from Jamf Pro. More information in the Jamf Pro Guide [here](https://github.com/sgmills/PrivilegesDemoter/wiki/Jamf-Pro-Guide#optional-use-a-jamf-pro-policy-to-trigger-notifications)

---

#### `useJamfPolicy` - Type: `Boolean`, Default Value: `False`, Required: `No`

When set to `true` PrivilegesDemoter will attempt to use a Jamf Pro policy to trigger the demotion reminder.

---

#### `jamfTrigger` - Type: `String`, Default Value: `privilegesDemote`, Required: `No`

Allows customizing the Jamf Pro trigger. Requires `useJamfPolicy` to be set to `true`

---

#### `mainText` - Type: `String`, Default Value: `[]`, Required: `No`

Defines the main text used in the notification popup. Use `\n` for a new line. Use two consecutive new-line characters (`\n\n`) to insert blank lines.

If left un-configured, the text will default to the following:

```
You are currently an administrator on this device.

It is recommended to operate as a standard user whenever possible.

Do you still require elevated privileges?
```

---

#### `excludedAdmins` - Type: `String`, Default Value: `[]`, Required: `No`

Enter the usernames of any users that should never be offered demotion by PrivilegesDemoter. Usernames are case sensitive and should be separated by a comma. Example `orgAdmin, jamfAdmin`

Note: `_mbsetupuser` and `root` users are always excluded from demotion.

---

#### `reminderThreshold` - Type: `Integer`, Default Value: `15`, Required: `No`

The threshold, in minutes, before users are offered the option to demote. More information [[here|Admin Threshold]]

---

#### `standaloneMode` - Type: `Boolean`, Default Value: `False`, Required: `No`

When set to `true` PrivilegesDemoter will not attempt to use SAP Privileges for demotion. Using in [[standalone mode|Standalone Mode]] requires an MDM policy to elevate the user.

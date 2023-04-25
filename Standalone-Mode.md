# Standalone Mode

Standalone Mode refers to using PrivilegesDemoter _without_ the use of SAP Privileges. Using PrivilegesDemoter in this way requires the ability to run a command with root privileges from some sort of Self-Service portal, such as Jamf Self Service. If your MDM provides this ability, you should be able to use PrivilegesDemoter in Standalone Mode. 

## Configuration

1. Install one of the "Standalone" PrivilegesDemoter packages.

2. Deploy a configuration profile in the `blog.mostlymac.privilegesdemoter` domain with the `standaloneMode` key set to `true`

3. Create a Self Service policy to run the following command:

    `/usr/local/mostlymac/PrivilegesDemoter.sh --elevate`
    
    [insert image here]
    
Users can then elevate themselves from your self service portal (as opposed to using SAP Privileges). PrivilegesDemoter will remind and demote users using `dseditgroup` instead of the `PrivilegesCLI`

Note: Using this method means that users will not be able to elevate privileges when their device is offline or otherwise unable to connect to your MDM server.
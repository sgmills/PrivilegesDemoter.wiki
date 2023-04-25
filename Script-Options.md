# Script Options

The `PrivilegesDemoter.sh` script has several options.

**Note: PrivilegesDemoter.sh must be run as `sudo` or `root`**

Use `sudo /usr/local/mostlymac/PrivilegesDemoter.sh --help` to see usage information. 

```
Usage: ./PrivilegesDemoter.sh [--options]

	[no flags]       If the current user has passed the admin threshold, offer to demote them.
	--elevate        Elevate the current user to administrator
	--demote         Demote the current user to standard
	--demote-silent  Demote the current user to standard silently
	--status         Displays the current user's privileges
	--admin-time     Display elapsed time since last PrivilegesDemoter run
	--help           Display this message
```


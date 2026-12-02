The password management script sets and changes passwords in the connected system. It is called with the password changes and resets that the Synchronization Service receives from the Password Change Notification Service (PCNS).

The script is called once for each user whose password is changed or reset. If you do not use password management, point the MA to an empty script (the script must exist).

## Enabling password management
The script is only called if password synchronization is set up in the Synchronization Service:
1. Install and configure the Password Change Notification Service (PCNS) on your domain controllers, with the Synchronization Service server as target.
2. In the Synchronization Service Manager, enable password synchronization (Tools > Options) and enable password synchronization on the Active Directory MA that receives the notifications.
3. In the properties of the PowerShell MA, go to **Configure Extensions** and tick **Enable password management**.

See Microsoft's documentation on [MIM 2016 password management](https://learn.microsoft.com/en-us/microsoft-identity-manager/infrastructure/mim2016-password-management) and [deploying PCNS](https://learn.microsoft.com/en-us/microsoft-identity-manager/deploying-mim-password-change-notification-service-on-domain-controller) for details.

## Sample script

```powershell
param
(
  $Username,
  $Password,
  $Credentials,
  $AuxUsername,
  $AuxPassword,
  $AuxCredentials,
  $ImpersonationDomain,
  $ImpersonationUsername,
  $ImpersonationPassword,
  $ConfigurationParameter,
  $Action, # 'Set' or 'Change'
  $OldPassword,
  $NewPassword,
  [switch] $UnlockAccount,
  [switch] $ForceChangeAtLogOn,
  [switch] $ValidatePassword
)
BEGIN
{
}
PROCESS
{
  # the account name of the user in the connected system
  $AccountName = $_.samaccountname
  Write-Debug "Action: $Action, DN: $($_.'[DN]'), account: $AccountName"
  Write-Debug "Unlock: $UnlockAccount, force change: $ForceChangeAtLogOn, validate: $ValidatePassword"

  # ... code that sets or changes the password in the connected system,
  #     using $NewPassword (and $OldPassword for changes) ...

  # if the password could not be set or changed, throw an error
  # throw "Failed"
}
END
{
}
```

If the password could not be set or changed, the script must throw an error (e.g. `throw "Failed"`). The error is returned to the Synchronization Service and written to the trace log (and to the Application Event Log, if event logging is enabled - see [Logging](Logging)).

> *WARNING* - never write passwords to a log or the trace log, not even when testing.

## Parameters
Besides the [parameters passed to all scripts](Script-parameters#parameters-passed-to-all-scripts), the password management script receives:
* `$Action` - `Set` for a password reset, `Change` for a password change
* `$OldPassword` - the old password (only for `Change`; empty for `Set`)
* `$NewPassword` - the new password
* `$UnlockAccount` - if set, the script should unlock the account
* `$ForceChangeAtLogOn` - if set, the script should make the user change the password at next logon (if the connected system supports it)
* `$ValidatePassword` - if set, the script should check that the password was set correctly (if possible)

The three switches are controlled by the password settings in the Synchronization Service. The password management script does not receive the `$Schema` parameter.

## The object in the pipeline
The `$_` object in the pipeline is a PSCustomObject with these properties:
* `[DN]` - the DN of the object
* `[RDN]` - the RDN of the object
* `DN` - the DN of the object (for backward compatibility)
* `[ObjectType]` - the object type of the object
* one property for each attribute that has a value on the connector space object (multi-valued attributes are arrays)

> *NOTE* - before version 6.0.1050.2025, the object was of type `CSEntry`. Scripts written for those versions that use `$_["attributename"].Value` must be changed to use `$_.attributename`.

This script is called on password changes and sets received from Password Change Notification Service (PCNS). If you do not use this, you should specify path to an empty script (script must exist).

The password change script is called once for each user that changes or has their password reset. If the password change/set is unsuccessful, the script should throw an error, i.e. `throw "Failed"`. The error is returned to the Synchronization Service and written to the trace log (and to the Application Event Log, if event logging is enabled - see [Logging](Logging)).

## Enabling password management
The script is only called if password synchronization is set up in the Synchronization Service:
1. Install and configure the Password Change Notification Service (PCNS) on your domain controllers, with the Synchronization Service server as target.
2. In the Synchronization Service Manager, enable password synchronization (Tools > Options) and enable password synchronization on the Active Directory MA that receives the notifications.
3. In the properties of the PowerShell MA, go to **Configure Extensions** and tick **Enable password management**.

See Microsoft's documentation for [MIM 2016 password management](https://learn.microsoft.com/en-us/microsoft-identity-manager/infrastructure/mim2016-password-management) and [deploying PCNS](https://learn.microsoft.com/en-us/microsoft-identity-manager/deploying-mim-password-change-notification-service-on-domain-controller) for details.

Below is a sample of a script that is called for password changes and sets -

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
 $Action, # will be set to either 'Set' or 'Change'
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
  # grab the sAMAccountName value for use with this
  # strange system, that we are sync'in passwords
  # with using this MA
  $AccountName = $_.samaccountname
  Write-Debug "Action: $Action, DN: $($_.'[DN]'), account: $AccountName"
  Write-Debug "Unlock: $UnlockAccount, force change: $ForceChangeAtLogOn, validate: $ValidatePassword"

  # ... code to set/change the password in the target system using $NewPassword (and $OldPassword for changes) ...

  # just throw an exception if the password set/change is unsuccessful
  # throw "Failed"
}
END
{
}
```

> *WARNING* - never write passwords to log files or the trace log, not even when testing.

## The object in the pipeline
As of version 6.0.1050.2025, the `$_` object passed in the pipeline for this script is a simple PSCustomObject (in earlier versions, it was an object of type `CSEntry`). Scripts written for earlier versions that use `$_["attributename"].Value` must be changed to use `$_.attributename`.

The object has the following properties -
* `[DN]` - the DN of the object
* `[RDN]` - the RDN of the object
* `DN` - the DN of the object (for backward compatibility)
* `[ObjectType]` - the object class of the object
* one property for each attribute that has a value on the connector space object (multi-valued attributes are arrays)

## Parameters
The `$Action` parameter allows you to act on either a password reset (`Set`) or a password change (`Change`) accordingly. If it is a password reset, you will not receive a value in the parameter `$OldPassword`.

There are a few options that are controlled through the FIM/MIM Synchronization Manager and the configuration is passed to the script as switches -
* If the `$UnlockAccount` switch is set, an account unlock should be performed by the script.
* If the `$ForceChangeAtLogOn` switch is set, the script should configure the account to change its password at next logon (if possible)
* If the `$ValidatePassword` switch is set, the script should validate that the password is set correctly, if possible.

The password management script does not receive the `$Schema` parameter.

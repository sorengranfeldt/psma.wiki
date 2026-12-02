The MA passes parameters to your scripts by name. This page lists all of them.

> *TIP* - declare all the parameters that a script receives, as in the templates on the script pages. If you add `[CmdletBinding()]` to a script, you must declare all of them; otherwise the script fails with a parameter binding error.

## Parameters passed to all scripts
| Parameter | Value |
|---|---|
| `$Username` | The username from the Connectivity page |
| `$Password` | The password from the Connectivity page (in clear text) |
| `$Credentials` | `$Username` and `$Password` as a PSCredential object (`$null` if either is empty) |
| `$AuxUsername` | The auxiliary username from the Connectivity page |
| `$AuxPassword` | The auxiliary password from the Connectivity page (in clear text) |
| `$AuxCredentials` | `$AuxUsername` and `$AuxPassword` as a PSCredential object (`$null` if either is empty) |
| `$ImpersonationDomain` | The impersonation domain from the Connectivity page |
| `$ImpersonationUsername` | The impersonation username from the Connectivity page |
| `$ImpersonationPassword` | The impersonation password from the Connectivity page (in clear text) |
| `$ConfigurationParameter` | The key/value pairs from Configuration parameters (see [Configuring](Configuring#connectivity-parameters)). Read a value like this: `$ConfigurationParameter['Environment']` |

The MA itself only uses the impersonation credentials (to start the PowerShell process). The other credentials are only passed to your scripts, so you can use them for whatever your scripts need.

## Additional parameters per script
| Parameter | Schema | Import | Export | Password | Value |
|---|:-:|:-:|:-:|:-:|---|
| `$Schema` | | ✔ | ✔ | | A PSCustomObject that describes the schema (see [Schema](Schema#using-the-schema-in-your-scripts-the-schema-parameter)) |
| `$OperationType` | | ✔ | | | `Full` or `Delta`, depending on the Run Profile |
| `$UsePagedImport` | | ✔ | | | `$true` if 'Use paged import' is ticked |
| `$PageSize` | | ✔ | | | The page size of the Run Profile (see [Paged imports](Import#paged-imports)) |
| `$ImportPageNumber` | | ✔ | | | The number of the current call in the run step, starting at 1 |
| `$ExportType` | | | ✔ | | `Full` or `Delta`, depending on the Run Profile |
| `$ExportPageNumber` | | | ✔ | | The number of the current call (batch) in the run step, starting at 1 |
| `$Action` | | | | ✔ | `Set` (password reset) or `Change` (password change) |
| `$OldPassword` | | | | ✔ | The old password (only for `Change`) |
| `$NewPassword` | | | | ✔ | The new password |
| `$UnlockAccount` | | | | ✔ | Switch: unlock the account |
| `$ForceChangeAtLogOn` | | | | ✔ | Switch: the user must change the password at next logon |
| `$ValidatePassword` | | | | ✔ | Switch: check that the password was set correctly |

## Global variables
Besides the parameters, the import script uses these global variables:
| Variable | Purpose |
|---|---|
| `$global:RunStepCustomData` | Watermark for delta imports (see [Delta imports](Import#delta-imports)) |
| `$global:MoreToImport` | Set to `$true` or `$false` in paged imports (see [Paged imports](Import#paged-imports)) |
| `$global:PageToken` | Paging information between calls in paged imports (see [Paged imports](Import#paged-imports)) |

> *WARNING* - passwords are passed to the scripts in clear text. Never write them to a log, the trace log or the pipeline.

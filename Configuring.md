The MA is an Extensible Connectivity 2.0 (ECMA 2.0) management agent. It supports import (full and delta), export and password management, and leaves all communication with the connected system to four PowerShell scripts that you write:

| Script | Purpose | Configured on |
|---|---|---|
| [Schema script](Schema) | Defines the object types and attributes of the MA | Connectivity |
| [Import script](Import) | Reads objects from the connected system | Global Parameters |
| [Export script](Export) | Writes changes to the connected system | Global Parameters |
| [Password Management script](PasswordManagement) | Sets and changes passwords (requires PCNS) | Global Parameters |

All four scripts must exist on the Synchronization Service server. If you do not use password management, point to an empty script.

Specify the full path of each script. A relative path is resolved from the working directory of the Synchronization Service (typically `%SystemRoot%\System32`). We recommend paths without spaces.

The MA expects your import to confirm your export: after an export, the next import must return the objects with the values that were exported. Otherwise FIM/MIM sees the export as not confirmed and tries to export the changes again.

You need a good working knowledge of PowerShell to write reliable scripts for the MA. You can find sample scripts in the [release section](https://github.com/sorengranfeldt/psma/releases) and on the [Samples](Samples) page.

## How scripts are executed
From version 6.x, all scripts run in a separate PowerShell process (an out-of-process runspace): `powershell.exe` for Windows PowerShell 5.1 or `pwsh.exe` for PowerShell 7. The MA starts a new process for each operation (schema refresh, import run step, export run step, password operation) and stops it when the operation ends.

Because the scripts run in a separate process, all parameters, pipeline objects and returned objects are serialized between the MA and the script. The objects your scripts receive are therefore _deserialized_ copies, with properties but no methods. See [Export](Export) and [Schema](Schema) for details.

## Connectivity parameters
* **Schema Script** - the full path of the [schema script](Schema).
* **Username** / **Password** - optional credentials that are passed to all scripts (see below).
* **Username (auxiliary)** / **Password (auxiliary)** - an optional second set of credentials that are passed to all scripts.
* **Domain (impersonate)** / **Username (impersonate)** / **Password (impersonate)** - optional credentials that all scripts run as (see below).
* **PowerShell Version** - `Windows PowerShell 5.1` (default) or `PowerShell 7`. See [PowerShell 7 Support](PS7--Support).
* **PowerShell 7 Executable Path** - the full path of `pwsh.exe`, e.g. `C:\Program Files\PowerShell\7\pwsh.exe`. Empty by default; required when PowerShell 7 is selected.
* **Configuration parameters** - extra key/value pairs that are passed to all scripts in the `$ConfigurationParameter` parameter. Put each pair on a separate line, with a comma or an equal sign between key and value (the first one on the line is used as separator), e.g.:
  * `Environment=PROD`
  * `Servername=sx01.contoso.com`

  In your scripts, you read a value like this: `$ConfigurationParameter['Environment']`.

## Global parameters
* **Import Script** - the full path of the [import script](Import).
* **Export Script** - the full path of the [export script](Export).
* **Use paged import** - tick this if your import script supports [paged imports](Import#paged-imports) (default off).
* **Password Management Script** - the full path of the [password management script](PasswordManagement). The script must exist, even if you do not use password management.
* **Export simple objects** - if ticked (default), the export script receives PSCustomObjects; otherwise it receives deserialized CSEntryChange objects. See [Export](Export#simple-or-complex-export-objects).
* **Use Windows PowerShell 5.1 for Export** - runs the export script on Windows PowerShell 5.1, even if the PowerShell Version is PowerShell 7 (default off). See [PowerShell 7 Support](PS7--Support#use-windows-powershell-51-for-export).

## Security context and credentials
The MA has three sets of credentials, all optional:
* **Username/Password** and **Username/Password (auxiliary)** are passed to all scripts as parameters, both as plain text and as PSCredential objects. The MA does not use them itself, so you can use them for whatever your scripts need (e.g. one account for the connected system and one for a database).
* **Impersonation** credentials are the account that all scripts run as.

Without impersonation credentials, all scripts run as the FIM/MIM Synchronization Service account (or the ECMA2Host service account). If both an impersonation username and password are specified, the MA starts the PowerShell process as that account. Impersonation works with both Windows PowerShell 5.1 and PowerShell 7. Note that:
* If the impersonation domain is empty, the account is treated as a local account. For a local account, we recommend entering the computer name as domain.
* The user profile of the impersonation account is loaded when the process starts.
* The MA grants the impersonation account access to the window station and desktop of the service's session. Without this, a process started from a Windows service under other credentials fails to initialize (exit code `C0000142` / STATUS_DLL_INIT_FAILED - see [Troubleshooting](Troubleshooting#problem-process-fails-to-start-with-impersonation-exit-code-c0000142)).
* The account that runs the scripts must be able to read the script files and run PowerShell scripts (see [Troubleshooting](Troubleshooting#problem-wrong-or-missing-powershell-execution-policy)).

## Security considerations
* Passwords from the Connectivity page are passed to the scripts in clear text. Never write them to a log, the trace log or the pipeline.
* The scripts run as the service account or the impersonation account. Anyone who can change the script files can run code as that account, so only give administrators write access to the script folder.
* Give the account that runs the scripts only the permissions that the scripts need in the connected system.

## Provisioning
You can provision to the MA with provisioning code or with synchronization rules. You must provide the anchor value yourself, unless the connected system creates it (see [Returning constructed anchors](Export#returning-constructed-anchors)). See also [Import](Import) and [Schema](Schema).

## Initial attribute flow
The only requirement for initial flows is a value for the DN or the anchor attribute (as defined in the schema). Of course, the connected system may need other values when an object is created.

## Attribute flow
You can flow any attribute from the metaverse to the connector space, including multi-valued attributes. All of them are available on the objects that the export script receives.

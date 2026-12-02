## Configuring the PowerShell Management Agent
The Management Agent (MA) is built on the Extensible Connectivity 2.0 Management Agent Framework (ECMA 2.0), provided as part of Forefront Identity Manager 2010 R2 and Microsoft Identity Manager 2016.

It operates as an import/export MA, enabling PowerShell scripts to collect objects for import and an export script for each Connector Space (CS) object of the MA. The names of the PowerShell scripts are defined in the Connectivity (schema script) and Global Parameters (import, export and password scripts) sections of the MA configuration (see below).

The MA functions in a state-based manner, implying that imports should confirm exports.

It utilizes three distinct PowerShell scripts (import, export and password management) in addition to a schema script, all of which must be located in a directory on the FIM/MIM Synchronization Service server. All four scripts must exist - if you do not use password management, specify the path to an empty script. It's recommended that these scripts be stored in paths without spaces.

It is also recommended to specify a full path for each script. If no path is specified, the path is resolved relative to the working directory of the Synchronization Service (typically `%SystemRoot%\System32`), which is not desirable.

You should have a fair amount of experience with PowerShell to write solid scripts that will work with this MA. In the [release section](https://github.com/sorengranfeldt/psma/releases) and on the [Samples](Samples) page, you'll find sample scripts to help you get started.

## How scripts are executed
As of version 6.x, all scripts are executed in a separate PowerShell process (an out-of-process runspace) - `powershell.exe` for Windows PowerShell 5.1 or `pwsh.exe` for PowerShell 7. A new process is started for each operation (schema refresh, import run step, export run step, password connection) and is terminated when the operation ends.

Because the scripts run in a separate process, all parameters, pipeline objects and returned objects are serialized between the MA and the script process. This means that objects passed to your scripts are _deserialized_ copies (properties only, no methods). See [Export](Export) and [Schema](Schema) for details.

## Connectivity parameters
* **Schema Script** - full path of the [schema script](Schema).
* **Username** / **Password** - optional credentials that are passed to all scripts (see below).
* **Username (auxiliary)** / **Password (auxiliary)** - an optional second set of credentials that are passed to all scripts.
* **Domain (impersonate)** / **Username (impersonate)** / **Password (impersonate)** - optional credentials used to run all scripts (see below).
* **PowerShell Version** - `Windows PowerShell 5.1` (default) or `PowerShell 7`.
* **PowerShell 7 Executable Path** - the full path of `pwsh.exe`, i.e. `C:\Program Files\PowerShell\7\pwsh.exe`. This field is empty by default and is required when PowerShell 7 is selected.
* **Configuration parameters** - additional key/value pairs passed to all scripts in the `$ConfigurationParameter` parameter. Each value should be on a separate line and key and value separated by a comma or an equal sign (the first occurrence is used as separator), i.e.
  * `Environment=PROD`
  * `Servername=sx01.contoso.com`

See [PowerShell 7 Support](PS7--Support) for more information on selecting the PowerShell engine.

## Global parameters
* **Import Script** - full path of the [import script](Import).
* **Export Script** - full path of the [export script](Export).
* **Use paged import** - tick this if your import script supports [paged imports](Import#paged-imports) (default off).
* **Password Management Script** - full path of the [password management script](PasswordManagement) (must exist, even if password management is not used).
* **Export simple objects** - if ticked (default), objects are passed to the export script as PSCustomObjects; otherwise as (deserialized) CSEntryChange objects. See [Export](Export#simple-or-complex-export-objects).
* **Use Windows PowerShell 5.1 for Export** - run export on Windows PowerShell 5.1 even if the connector's PowerShell Version is PowerShell 7 (default off). See [PowerShell 7 Support](PS7--Support#use-windows-powershell-51-for-export).

## Security context and credentials
The MA supports three sets of credentials (all optional) -
* **Username/Password** and **Username/Password (auxiliary)** are passed to all scripts as parameters (both as plain username/password and as PSCredential objects). The MA does not use these itself.
* **Impersonation** credentials are used as the security context under which all scripts are run.

This provides you with some nice options for mixing and matching credentials to build scripts that work under the correct security context.

All scripts are executed in the security context of the FIM/MIM Synchronization Service account (or the ECMA2Host service account) if you do not specify impersonation credentials. If both an impersonation username and password are specified, the PowerShell process is started as the specified user. Impersonation is supported for both Windows PowerShell 5.1 and PowerShell 7 (as of version 6.0.1050.2025). Please note -
* If the impersonation domain is left empty, the account is treated as a local account. For a local account, you can also specify the computer name as domain.
* The user profile of the impersonation account is loaded when the process is started.
* The MA grants the impersonation account access to the window station and desktop of the service's session. Without this, a process started from a Windows service under other credentials fails to initialize (exit code `C0000142` / STATUS_DLL_INIT_FAILED - see [Troubleshooting](Troubleshooting#problem-process-fails-to-start-with-impersonation-exit-code-c0000142)).
* The account that runs the scripts must have the necessary permissions to read the script file location and execute PowerShell scripts (see [Troubleshooting](Troubleshooting#problem-wrong-or-missing-powershell-execution-policy)).

## Provisioning
Provisioning to the MA can be done through traditional provisioning code or through Synchronization Rules. It’s up to the user of the MA to specify the anchor attribute value. Also, the MA supports datasource constructed anchors. You can find more on specifying anchor values in the [Import](Import), [Export](Export#returning-constructed-anchors) and [Schema](Schema) documentation.

## Initial attribute flow
There are no requirements for initial flow attributes other than populating the DN or anchor attribute (specified in the schema). However, you should of course consider requirements for initial values for the system that you are managing through the scripts.

## Normal attribute flow
You can flow any available attribute from the metaverse to the connector space (even multi-valued attributes) and they are all discoverable through the objects passed in the pipeline to the export script.

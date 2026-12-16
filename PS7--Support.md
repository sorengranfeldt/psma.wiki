From version 6.x, the MA can run your scripts on either **Windows PowerShell 5.1** or **PowerShell 7**:

- **Windows PowerShell 5.1** (default) - fully compatible with scripts written for earlier versions of the MA.
- **PowerShell 7** - gives you the newer language features (e.g. `ForEach-Object -Parallel`, the ternary `? :` and null-coalescing `??` operators) and modules that only run on PowerShell 7.

Both engines support impersonation (see [Configuring](Configuring#security-context-and-credentials)).

## Selecting the engine
The engine is selected per management agent with the **PowerShell Version** setting in the Connectivity parameters:

- **Windows PowerShell 5.1** (default) - all scripts run in `powershell.exe`.
- **PowerShell 7** - all scripts run in `pwsh.exe`, unless [Use Windows PowerShell 5.1 for Export](#use-windows-powershell-51-for-export) is ticked.

With both engines, the MA starts a separate PowerShell process for each operation (see [Configuring](Configuring#how-scripts-are-executed)). If the selected engine cannot be started, the operation fails and the error is written to the trace log.

## Setting up PowerShell 7
1. **Install PowerShell 7** on the server with the MSI package from the [official PowerShell releases page](https://github.com/PowerShell/PowerShell/releases). Microsoft recommends the MSI package for servers. Use a currently supported release, preferably the latest LTS release (see the [PowerShell support lifecycle](https://learn.microsoft.com/en-us/powershell/scripting/install/powershell-support-lifecycle)). Do not use the Microsoft Store version: it is installed for a single user only, so the service account cannot use it.
2. **Configure the MA** - set **PowerShell Version** to `PowerShell 7` and enter the full path of `pwsh.exe` in **PowerShell 7 Executable Path** (e.g. `C:\Program Files\PowerShell\7\pwsh.exe`). The path is required; it is not read from the PATH environment variable. The MA checks that the file exists when you save the configuration.

## Script compatibility
Scripts that run on Windows PowerShell 5.1 cannot use syntax that only exists in PowerShell 7. This matters if you:
- switch a management agent from PowerShell 7 back to Windows PowerShell 5.1, or
- tick [Use Windows PowerShell 5.1 for Export](#use-windows-powershell-51-for-export) - the **export** script then runs on Windows PowerShell 5.1, even though the connector is set to PowerShell 7.

PowerShell 7-only syntax (the ternary operator `? :`, null-coalescing `??`, the chain operators `&&` and `||`, `ForEach-Object -Parallel`) fails on Windows PowerShell 5.1, usually with a parse error that stops the run.

```powershell
# PowerShell 7 only - fails on Windows PowerShell 5.1
$result = $value ?? "default"
$status = $condition ? "success" : "failure"

# Works on both
$result = if ($value) { $value } else { "default" }
$status = if ($condition) { "success" } else { "failure" }
```

## Execution policy
The two engines are started differently:
- `pwsh.exe` (PowerShell 7) is started with `-ExecutionPolicy Bypass`.
- `powershell.exe` (Windows PowerShell 5.1) is started without this argument, so the execution policy configured on the server applies.

An execution policy that is set through Group Policy always takes precedence, also over `-ExecutionPolicy Bypass`. Note also that Windows PowerShell 5.1 and PowerShell 7 store their execution policy separately, so setting it in one does not change the other. See [Troubleshooting](Troubleshooting#problem-wrong-or-missing-powershell-execution-policy) for symptoms and solutions.

This difference is a known issue ([#42](https://github.com/sorengranfeldt/psma/issues/42)) and is planned to be made consistent in a later release ([milestone 6.2](https://github.com/sorengranfeldt/psma/milestone/2)).

## Use Windows PowerShell 5.1 for Export
The **PowerShell Version** setting applies to schema, import, export and password operations alike. The Global Parameter **Use Windows PowerShell 5.1 for Export** (off by default) lets you override it for export only:

- When ticked, export operations always run in `powershell.exe` (Windows PowerShell 5.1), even if the connector is set to PowerShell 7.
- Schema, import and password operations still use the connector's PowerShell Version.

> *NOTE* - When ticked, the export script is subject to the server's execution policy, because Windows PowerShell 5.1 is started without `-ExecutionPolicy Bypass` (see [Execution policy](#execution-policy)). Check the execution policy before you tick it, or an export that worked on PowerShell 7 can fail with "cannot be loaded".

This is useful when the import script needs PowerShell 7 but the export script does not. Under the ECMA Connector Host (ECMA2Host) used by the Microsoft Entra provisioning agent, a new PowerShell process is started for every export, and `powershell.exe` starts considerably faster than `pwsh.exe`. Running export on Windows PowerShell 5.1 can therefore save several seconds per exported object, most noticeably when the export itself is a single, fast API call. Under the FIM/MIM Synchronization Service the gain is small, because the process is started once per run step.

Tick it only if the export script contains no PowerShell 7-only syntax (see [Script compatibility](#script-compatibility)).

## Troubleshooting PowerShell 7
If PowerShell 7 fails to start, look in the trace log (see [Logging](Logging)) for the messages `powershell-runspace-open failed` and `powershell-exited`. Both include the exit code of the process.

- **PowerShell 7 is missing or the path is wrong** - make sure PowerShell 7 is installed with the MSI package and that **PowerShell 7 Executable Path** points to `pwsh.exe`.
- **Unsupported PowerShell version** - if you run an older PowerShell 7 release that is out of support, upgrade to the current LTS release.
- **Exit code `C0000142` with impersonation** - the impersonation account could not initialize the process in the service's session. See [Troubleshooting](Troubleshooting#problem-process-fails-to-start-with-impersonation-exit-code-c0000142).

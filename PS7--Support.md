Starting with version 6.x, the PSMA supports **both Windows PowerShell 5.1 and PowerShell 7** -

- **Windows PowerShell 5.1** (default) - Maintains full backward compatibility with existing scripts
- **PowerShell 7** - Modern language features (i.e. `ForEach-Object -Parallel`, ternary and null-coalescing operators) and modules that require PowerShell 7

Both engines support impersonation (as of version 6.0.1050.2025) - see [Configuring](Configuring#security-context-and-credentials).

### Engine selection
The PowerShell version is selected per management agent in the Connectivity parameters -

- **Windows PowerShell 5.1** (default): Uses Windows PowerShell 5.1 (`powershell.exe`) for all operations
- **PowerShell 7**: Uses PowerShell 7 (`pwsh.exe`) for all operations (unless [Use Windows PowerShell 5.1 for Export](#use-windows-powershell-51-for-export-per-connector-override) is ticked)

With both engines, the scripts run in a separate PowerShell process that is started by the MA for each operation (see [Configuring](Configuring#how-scripts-are-executed)). There is no automatic fallback from one engine to the other; if the selected engine cannot be started, the operation fails and the error is written to the trace log.

Windows PowerShell 5.1 remains the default to ensure compatibility with existing implementations.

### Script Compatibility Warning

Scripts that are run by Windows PowerShell 5.1 cannot use PowerShell 7-only syntax. This is relevant if you -
- switch a management agent from PowerShell 7 back to Windows PowerShell 5.1, or
- tick [Use Windows PowerShell 5.1 for Export](#use-windows-powershell-51-for-export-per-connector-override) - then the **export** script runs under Windows PowerShell 5.1, even though the connector is set to PowerShell 7.

PowerShell 7-only syntax (ternary operators `?:`, null coalescing `??`, chain operators `&&` `||`, `ForEach-Object -Parallel`) will **fail** when executed under Windows PowerShell 5.1, typically with a parse error that stops the run.

Example of problematic syntax:
```powershell
# PowerShell 7 only - will fail in Windows PowerShell 5.1
$result = $value ?? "default"
$status = $condition ? "success" : "failure"
```

Example of compatible syntax:
```powershell
# Works in both versions
$result = if ($value) { $value } else { "default" }
$status = if ($condition) { "success" } else { "failure" }
```

### Configuration

1. **Install PowerShell 7** - Use the MSI installer from the [official PowerShell releases page](https://github.com/PowerShell/PowerShell/releases)
2. **Configure the PSMA** - Set PowerShell Version to "PowerShell 7" in Connectivity parameters and provide the full path of `pwsh.exe` in 'PowerShell 7 Executable Path' (e.g. `C:\Program Files\PowerShell\7\pwsh.exe`). The path is required when PowerShell 7 is selected; it is not read from the PATH environment variable.
3. **No additional privileges required** - When PowerShell 7 is selected, scripts will be run using PowerShell 7.

> *NOTE* - `pwsh.exe` is started with `-ExecutionPolicy Bypass`, so the execution policy does not apply to scripts run by PowerShell 7. Windows PowerShell 5.1 is started without this argument, so the execution policy of the server applies (see [Troubleshooting](Troubleshooting#problem-wrong-or-missing-powershell-execution-policy)).

### Use Windows PowerShell 5.1 for Export (Per-Connector Override)

A connector's **PowerShell Version** setting normally applies to import, export, schema and password operations alike. A separate Global Parameter, **Use Windows PowerShell 5.1 for Export**, lets you override this for export only (available from version 6.1.0604.2026) -

- **Off by default**
- When ticked, **export** operations always spawn `powershell.exe` (Windows PowerShell 5.1) instead of `pwsh.exe`, regardless of the connector's selected PowerShell Version
- **Import, schema and password management** operations continue to use the connector's selected PowerShell Version unchanged

This is most useful when a connector's import script needs PowerShell 7 features (`ForEach-Object -Parallel`, modern cmdlets), but the export script doesn't. Both engines run as a separate spawned process, but under the Microsoft Entra provisioning agent's ECMA Connector Host (ECMA2Host), a fresh process is spawned per export operation, so `pwsh.exe`'s CLR cold-start cost is paid on every event. `powershell.exe` starts noticeably faster since .NET Framework is already resident on Windows, so switching export alone to Windows PowerShell 5.1 avoids repeatedly paying that cost:

- **Measured across five production connectors: 1.3× to 3.5× faster end-to-end per account, saving roughly 2–11 seconds per export cycle**
- Largest savings on connectors whose per-account work is a single lightweight API call (SOAP, REST) — almost all the PowerShell 7 time there was startup overhead
- Smaller but consistent savings on connectors with heavier per-account work (multi-step lookups, SMB file I/O), since only the startup overhead is eliminated
- Less impactful for FIM/MIM Synchronization Service runs, where the engine starts once per run step rather than once per event

**Enable this when:**
- The import script needs PowerShell 7 **and**
- The export script uses no PowerShell 7-only syntax (see Script Compatibility Warning above) — verify before enabling

### Troubleshooting PowerShell 7

If PowerShell 7 fails to start, check the trace log (see [Logging](Logging)) for the messages `powershell-runspace-open failed` and `powershell-exited`, which include the exit code of the process.

1. **Missing PowerShell 7 or wrong path**: Ensure PowerShell 7 is installed using the MSI installer from the [official releases page](https://github.com/PowerShell/PowerShell/releases) (avoid the Windows Store version) and that 'PowerShell 7 Executable Path' points to `pwsh.exe`. The MA validates that the file exists when you save the configuration.

2. **Missing Visual C++ Redistributables**: Some PowerShell 7 installations require the Microsoft Visual C++ Redistributable (x64). Download and install the latest supported version from the [Microsoft website](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist).

3. **.NET runtime compatibility**: PowerShell 7.5 is built on .NET 9 and PowerShell 7.4 LTS on .NET 8. If you experience problems with the latest version on your server's Windows version, consider using the current PowerShell LTS release.

4. **Impersonation**: If the process fails with exit code `C0000142` when impersonation is configured, the impersonation account could not initialize the process in the service's session. See [PowerShell 7 on Windows Server](PS7--on-Windows-Server).

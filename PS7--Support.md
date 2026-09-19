Starting with version 6.x, the PSMA now supports **both Windows PowerShell 5.1 and PowerShell 7.5+** through a hybrid engine selection system -

- **Windows PowerShell 5.1** (default) - Maintains full backward compatibility and handles all impersonated operations
- **PowerShell 7.5+** - Modern features and better performance

### Hybrid Engine Approach
The PowerShell version is user-selectable in the Connectivity parameters -

- **Windows PowerShell 5.1** (default): Always uses Windows PowerShell 5.1 for all operations
- **PowerShell 7**: Uses PowerShell 7 for all operations

Windows PowerShell 5.1 remains the default to ensure compatibility with existing implementations.

### Script Compatibility Warning

When PowerShell 7 is selected, ensure your scripts are compatible with **both** PowerShell versions:

- **PowerShell 7-only syntax** (ternary operators `?:`, null coalescing `??`, chain operators `&&` `||`) will **fail** when executed under Windows PowerShell 5.1
- **Error behavior**: Scripts with PowerShell 7-specific syntax will throw `Stopped-DLL-Exception` or similar FIM/MIM errors when fallback occurs
- **Recommendation**: Use PowerShell syntax compatible with both versions, or implement version-specific conditional logic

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

### Simplified Configuration

PowerShell 7 configuration is greatly simplified:

1. **Install PowerShell 7** - Use the MSI installer from the [official PowerShell releases page](https://github.com/PowerShell/PowerShell/releases)
2. **Configure the PSMA** - Set PowerShell version to "PowerShell 7" in Connectivity parameters and provide the path (e.g. c:\Program Files\Powershell\7\pwsh.exe)
3. **No additional privileges required** - When PowerShell 7 is selected, scripts will be run using PowerShell 7.

### Use Windows PowerShell 5.1 for Export (Per-Connector Override)

A connector's **PowerShell Version** setting normally applies to import, export, schema and password operations alike. A separate Global Parameter, **Use Windows PowerShell 5.1 for Export**, lets you override this for export only -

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

### Troubleshooting PowerShell 7 Installation

If PowerShell 7 fails to initialize for non-impersonated operations:

**Installation issues:**
1. **Missing PowerShell 7**: Ensure PowerShell 7 is installed using the MSI installer from the [official releases page](https://github.com/PowerShell/PowerShell/releases). Avoid Windows Store or other package managers.

2. **Missing Visual C++ Redistributables**: PowerShell 7 requires the Microsoft Visual C++ Redistributable for Visual Studio 2019 (x64). Download and install from the [Microsoft website](https://download.visualstudio.microsoft.com/download/pr/40b59c73-1480-4caf-ab5b-4886f176bf71/D62841375B90782B1829483AC75695CCEF680A8F13E7DE569B992EF33C6CD14A/VC_redist.x64.exe).

3. **PowerShell 7.5+ and .NET 9.0 compatibility**: For maximum compatibility, consider using PowerShell 7.4 LTS which uses .NET 8.0. Download from the [PowerShell releases page](https://github.com/PowerShell/PowerShell/releases/tag/v7.4.6).

4. **PATH environment variable**: Ensure PowerShell 7 is properly added to the system PATH. The default installation path is `C:\Program Files\PowerShell\7\`.

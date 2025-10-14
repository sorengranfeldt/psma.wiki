Starting with version 6.x, the PSMA now supports **both Windows PowerShell 5.1 and PowerShell 7.5+** through a hybrid engine selection system -

- **Windows PowerShell 5.1** (default) - Maintains full backward compatibility and handles all impersonated operations
- **PowerShell 7.5+** - Modern features and better performance for non-impersonated operations

### Hybrid Engine Approach

**IMPORTANT**: PowerShell 7 impersonation is not currently implemented. The PowerShell version is user-selectable in the Connectivity parameters:

- **Windows PowerShell 5.1** (default): Always uses Windows PowerShell 5.1 for all operations, including impersonation
- **PowerShell 7**: Uses PowerShell 7 for operations, but automatically falls back to Windows PowerShell 5.1 when impersonation credentials are configured

This hybrid approach gives you PowerShell 7's modern features and performance when possible, with automatic fallback to Windows PowerShell 5.1 only when impersonation is configured.

Windows PowerShell 5.1 remains the default to ensure compatibility with existing implementations. For detailed information, see [PowerShell Version Support](PS7--on-Windows-Server.md).

### Configuration Notes

You can configure PowerShell 7 without worrying about impersonation compatibility. When PowerShell 7 is selected:

- **Operations without impersonation credentials**: Executed with PowerShell 7 for best performance
- **Operations with impersonation credentials configured**: Automatically fall back to Windows PowerShell 5.1 for reliable compatibility

No special Windows user rights configuration is required for PowerShell 7 since impersonated operations automatically fall back to Windows PowerShell 5.1.

### ⚠️ Script Compatibility Warning

**IMPORTANT**: When PowerShell 7 is selected and impersonation credentials are configured, ensure your scripts are compatible with **both** PowerShell versions:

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
3. **No additional privileges required** - When PowerShell 7 is selected, scripts will be run using PowerShell 7 
4. **Automatic PowerShell fallback** - When PowerShell 7 is selected as the engine and impersonation credentials are configured, the PSMA automatically falls back to Windows PowerShell 5.1.

### Troubleshooting PowerShell 7 Installation

If PowerShell 7 fails to initialize for non-impersonated operations:

**Installation issues:**
1. **Missing PowerShell 7**: Ensure PowerShell 7 is installed using the MSI installer from the [official releases page](https://github.com/PowerShell/PowerShell/releases). Avoid Windows Store or other package managers.

2. **Missing Visual C++ Redistributables**: PowerShell 7 requires the Microsoft Visual C++ Redistributable for Visual Studio 2019 (x64). Download and install from the [Microsoft website](https://download.visualstudio.microsoft.com/download/pr/40b59c73-1480-4caf-ab5b-4886f176bf71/D62841375B90782B1829483AC75695CCEF680A8F13E7DE569B992EF33C6CD14A/VC_redist.x64.exe).

3. **PowerShell 7.5+ and .NET 9.0 compatibility**: For maximum compatibility, consider using PowerShell 7.4 LTS which uses .NET 8.0. Download from the [PowerShell releases page](https://github.com/PowerShell/PowerShell/releases/tag/v7.4.6).

4. **PATH environment variable**: Ensure PowerShell 7 is properly added to the system PATH. The default installation path is `C:\Program Files\PowerShell\7\`.

If PowerShell 7 fails to initialize, the PSMA will automatically fall back to Windows PowerShell 5.1 for all operations, ensuring your management agent continues to function normally.
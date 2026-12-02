# PowerShell 7 on Windows Server

## Summary
- **PowerShell 7 on Windows Server** is supported, provided that PowerShell 7 (and the .NET runtime it uses) is supported on the server's Windows version.
- **Execution context**: Without impersonation, scripts run under the FIM/MIM Synchronization Service account (or the ECMA2Host service account). With impersonation, the `pwsh.exe` (or `powershell.exe`) process is started as the impersonation account.
- **PowerShell 7 features**: All PowerShell 7 language features and modules can be used in your scripts (ternary operators, `ForEach-Object -Parallel`, chain operators etc.).
- **Out-of-process execution**: Both Windows PowerShell 5.1 and PowerShell 7 run in a separate process, started by the MA for each operation.

## Impersonation
As of version 6.0.1050.2025, impersonation is supported for both Windows PowerShell 5.1 and PowerShell 7. When impersonation is configured, the MA -
- starts the PowerShell process with the impersonation credentials and loads the user profile of the account, and
- grants the impersonation account access to the window station and desktop of the service session, as a process started from a Windows service under other credentials otherwise fails to initialize (exit code `C0000142` / STATUS_DLL_INIT_FAILED).

Earlier 6.0 builds had problems with PowerShell 7 and impersonation on older Windows Server versions (i.e. Windows Server 2012 R2). If you experience process start failures with impersonation, upgrade to the latest version of the MA, and preferably use a current Windows Server version.

## Errors
The MA does not detect the Windows Server version or check for supported combinations up front. If the PowerShell process cannot be started, the error (including the process exit code) is written to the trace log - use DebugView with 'Capture Global Win32' enabled (see [Logging](Logging)) - and the operation fails.

## Recommendation
- Use **PowerShell 7** when your scripts need PowerShell 7 features or modules; otherwise Windows PowerShell 5.1 is fine.
- Use a current Windows Server version with the latest PowerShell 7 LTS release.

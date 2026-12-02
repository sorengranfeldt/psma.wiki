## Trace log
The MA writes detailed trace information. When you configure the MA and develop and test scripts, use a tool like [DebugView](https://learn.microsoft.com/en-us/sysinternals/downloads/debugview) to read it.

> *TIP* - in DebugView, enable 'Capture Global Win32' in the Capture menu, because the MA runs inside a service. For a more readable trace log, clear "_Force Carriage Returns_" under Options.

Output from `Write-Debug`, `Write-Verbose`, `Write-Progress`, `Write-Warning` and `Write-Error` in your scripts is also written to the trace log (see [Troubleshooting](Troubleshooting#trace-and-debug-information-from-your-scripts)).

## Application Event Log
The MA can write warnings and errors to the Application Event Log (source "PowerShell Management Agent"). This is only enabled if this registry key exists on the server:

* `HKEY_LOCAL_MACHINE\SOFTWARE\Granfeldt\FIM\ManagementAgents\PowerShell`

If the key exists, the MA creates the event log source if it is missing. If the service account does not have permission to do so, create the key and the source in an elevated PowerShell prompt:

```powershell
New-Item -Path "HKLM:\SOFTWARE\Granfeldt\FIM\ManagementAgents\PowerShell" -Force
New-EventLog -Source "PowerShell Management Agent" -LogName Application
```

If the registry key does not exist, the MA does not write to the event log itself. Errors that make a run fail are still logged in the Application Event Log by the FIM/MIM Synchronization Service.

To write your own output from the scripts to the Application Event Log, see [this example](https://blog.darrenjrobinson.com/sending-granfeldt-powershell-management-agent-events-to-the-windows-application-event-log/).

## Logging to a file (no longer supported)
Versions before build 5.5.3508 could log to a file, set with the registry value `DebugLogFilename`. This is no longer supported. If the value still exists, the MA writes a warning to the trace log; remove the value and use DebugView or a similar tool instead.

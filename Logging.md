# Using PowerShell Management Agent logging
## Tracing
The PS MA extensively utilizes tracing throughout the code. When writing, configuring and testing scripts, you can use a tool like [DebugView](https://learn.microsoft.com/en-us/sysinternals/downloads/debugview) to catch tracing information from this MA.

> *TIP* - make sure that 'Capture Global Win32' is enabled in the Capture menu of DebugView, since the MA runs inside a service. For a more readable trace log in DebugView, you should remove the checkmark at "_Force Carriage Returns_" under Options in DebugView.

Output from `Write-Debug`, `Write-Verbose`, `Write-Progress`, `Write-Warning` and `Write-Error` in your scripts is also sent to the trace log (see [Troubleshooting](Troubleshooting#trace-and-debug-information-from-your-scripts)).

## Application Event Log
The MA can write warnings and errors to the Application Event Log (source "PowerShell Management Agent"). This is only enabled if the following registry key exists on the server -

* `HKEY_LOCAL_MACHINE\SOFTWARE\Granfeldt\FIM\ManagementAgents\PowerShell`

If the key exists, the MA tries to create the event log source if it does not exist. If the service account does not have permissions to do this, create the source manually in an elevated PowerShell prompt -

```powershell
New-Item -Path "HKLM:\SOFTWARE\Granfeldt\FIM\ManagementAgents\PowerShell" -Force
New-EventLog -Source "PowerShell Management Agent" -LogName Application
```

If the registry key does not exist, the MA does not write to the event log itself. Errors that cause a run to fail are still logged by the FIM/MIM Synchronization Service in the Application Event Log.

To send general output from PSMA scripts to the Windows Application Event log, see [this example](https://blog.darrenjrobinson.com/sending-granfeldt-powershell-management-agent-events-to-the-windows-application-event-log/). 

## Logging to file (no longer supported)
Versions before build 5.5.3508 supported logging to a file through the registry value `DebugLogFilename`. This is no longer supported. If the value is still present, the MA writes a warning to the trace log; you should remove the value and use DebugView or similar instead.

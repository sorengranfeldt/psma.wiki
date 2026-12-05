This page collects tips for finding and fixing problems with the MA, many of them shared by users of the MA.

Free support is not available, but you can ask questions in the community forums (e.g. Microsoft Q&A for Microsoft Identity Manager) and report bugs as [issues on GitHub](https://github.com/sorengranfeldt/psma/issues). You can also try the [PSMA AI Assistant](https://chatgpt.com/g/g-lxQzqGMp5-granfeldt-powershell-ma-assistent). If you have useful scripts for the MA, you are welcome to send them to soren@granfeldt.dk, and I will make them available to others (please do not use this address for support questions).

## General troubleshooting
The MA writes detailed trace information. When you configure the MA and develop and test scripts, use a tool like [DebugView](https://learn.microsoft.com/en-us/sysinternals/downloads/debugview) to read it (see [Logging](Logging)):
* Enable 'Capture Global Win32' in the Capture menu.
* For a more readable trace log, clear "Force Carriage Returns" under Options.

Other errors and warnings are written to the Application Event Log on the Synchronization Service server (see [Logging](Logging) for how to enable event logging from the MA).

## Trace and debug information from your scripts
Output from `Write-Debug`, `Write-Verbose`, `Write-Progress`, `Write-Warning` and `Write-Error` in your scripts is written to the trace log. Output from `Write-Host` and `Write-Information` is not captured.

`Write-Debug` and `Write-Verbose` only produce output if the matching preference variable is set to `Continue`, so set it at the start of your scripts:

```powershell
$DebugPreference = 'Continue'
$VerbosePreference = 'Continue'
```

To check which account your scripts run as, write it to the trace log:

```powershell
Write-Debug ( [Environment]::UserName )
Write-Debug ( [Environment]::UserDomainName )
Write-Debug ( [Environment]::MachineName )
Write-Debug ( [Security.Principal.WindowsIdentity]::GetCurrent().Name )
```

> *NOTE* - `Write-Error` and other non-terminating errors are only written to the trace log; they do not stop the run. Use `throw` if an error should stop the run.

## Problem: Windows PowerShell 5.1 is missing
Version 6.x of the MA requires Windows PowerShell 5.1 (`powershell.exe`) on the server, also when PowerShell 7 is selected (see [Installing](Installing#supported-platforms)). For problems with PowerShell 7, see [PowerShell 7 Support](PS7--Support#troubleshooting-powershell-7).

## Problem: stopped-extension-dll-instantiation
If event logging is enabled (the registry key `HKLM\SOFTWARE\Granfeldt\FIM\ManagementAgents\PowerShell` exists - see [Logging](Logging)), the MA needs the event log source "PowerShell Management Agent". The MA tries to create it, and if the service account does not have permission to do so, you may get this error. Create the source in an elevated PowerShell prompt:

```powershell
New-EventLog -Source "PowerShell Management Agent" -LogName Application
```

## Problem: Wrong or missing PowerShell execution policy
Make sure that the FIM/MIM Synchronization Service account (or the impersonation account, if configured) can run scripts on the server. One way to test this is to start a PowerShell prompt as that account (Run as different user) and run the scripts from there. Also check that the execution policy is set correctly (see [Set-ExecutionPolicy](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/set-executionpolicy)).

The MA starts PowerShell 7 (`pwsh.exe`) with `-ExecutionPolicy Bypass`, so normally the execution policy only matters for Windows PowerShell 5.1. If you have selected PowerShell 7 and ticked 'Use Windows PowerShell 5.1 for Export', it only matters for the export script. Two exceptions:
* An execution policy set through Group Policy always takes precedence, also over `-ExecutionPolicy Bypass`, so it applies to PowerShell 7 as well.
* Windows PowerShell 5.1 and PowerShell 7 store their execution policy separately. Setting it with `Set-ExecutionPolicy` in one does not change the other.

## Problem: Process fails to start with impersonation (exit code C0000142)
If impersonation is configured and the trace log shows that the PowerShell process exited with exit code `C0000142`, the impersonation account could not initialize the process. Check the impersonation domain, username and password, and make sure you run the latest version of the MA. See [Configuring](Configuring#security-context-and-credentials) for how the MA starts the process with impersonation.

## Problem: The DLL is blocked
Windows blocks files downloaded from the internet, and a blocked DLL cannot be loaded. Unblock the zip file before you extract it (right-click > Properties > Unblock, or `Unblock-File`). You can read more about this [here](http://web.archive.org/web/20251110045538/http://blog.goverco.com/2011/08/annoying-little-feature-got-me.html).

## Problem: Error on schema refresh
If the MA cannot interpret the output of the schema script, you get this error:

_Unable to retrieve schema. Error: An anchor attribute defined by the extension must not be of type Reference or Boolean. A multivalued attribute defined by the extension must not be of type Boolean._

The message can be misleading. Often the reason is simply that no anchor is defined. See [Schema](Schema) for how to write the schema script.

Other possible causes:
* The account that runs the scripts cannot run the schema script (see the execution policy problem above).
* The path to the schema script contains spaces. We recommend script paths without spaces.

## Problem: Objects are missing after import
Only hashtables are imported. If your import script returns `[ordered]@{}` or `[PSCustomObject]` objects, they are skipped (look for `invalid-object-in-pipeline` in the trace log). Attributes that are not defined in the schema for the object type are skipped too. See [Import](Import).

## Problem: Non-ASCII characters change with PowerShell 7
With PowerShell 7 selected, `Skærbæk` arrives in the connector space as `Sk‘rb‘k`, `Brønderslev` as `Br›nderslev` (or `Bronderslev`), and `Århus` gets an invisible control character instead of the Å – although the value is right inside the script, for example when you write it to a file. Exports are affected the other way: `æ` arrives in the export script as `µ`.

The cause is the first PowerShell 7 engine in versions 6.0.1004–6.0.1030. It read the output of `pwsh.exe` as text in the server's ANSI code page (1252), while `pwsh.exe` wrote it in the console code page (OEM 850 or 437). Every character outside ASCII is affected.

Upgrade to the latest version. Since 6.0.1050 the scripts run in an out-of-process runspace, and text passes unchanged in both directions with PowerShell 7 and Windows PowerShell 5.1. You do not need to change your scripts. See the [release notes](Release-notes) for the other changes since 6.0.1030, and [issue #49](https://github.com/sorengranfeldt/psma/issues/49) for the details.

## Problem: Attribute names with different casing
Attribute names are case-sensitive in the FIM/MIM synchronization engine, so `samaccountname` is not the same as `sAMAccountName`. Always use the same casing in your scripts as in the schema script.

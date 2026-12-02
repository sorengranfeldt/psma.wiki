_NEW_ - Get help from the MA from the [PSMA AI Assistant](https://chatgpt.com/g/g-lxQzqGMp5-granfeldt-powershell-ma-assistent)

I want to emphasize that this is a free product, and as such, no free support is offered. For general questions, please post them in the community forums (e.g. Microsoft Q&A for Microsoft Identity Manager), where helpful individuals (including myself occasionally) are available to assist. Bugs can be reported as [issues on GitHub](https://github.com/sorengranfeldt/psma/issues).

If you wish to purchase this Management Agent with support, please contact me at soren@granfeldt.dk for pricing and details. Additionally, if you encounter any issues or have useful scripts for the MA, feel free to send them to soren@granfeldt.dk, and I will make them available for public download. However, please do not use this email for support inquiries, as direct support is not available without a purchase.

Your contributions can help enhance the quality and reach of this Management Agent. Below, you’ll find tips and tricks shared by the community and users of this MA.

***

## General troubleshooting
The MA uses extensive tracing throughout the code. So, when configuring and creating/testing scripts, you can use a tool like [DebugView](https://learn.microsoft.com/en-us/sysinternals/downloads/debugview) to catch tracing information from this MA.

Ensure 'Capture Global Win32' is enabled in the Capture menu. For a more readable trace log in DebugView, remove the tick mark at "Force Carriage Returns" under Options in DebugView.

Other errors and warnings can be found in the Application Event Log on your Synchronization Server (see [Logging](Logging) for how to enable event logging from the MA).

***

## Trace and debug information from your scripts
As of version 5.5.1.1017, you can use `Write-Debug`, `Write-Verbose`, `Write-Progress`, `Write-Warning` and `Write-Error` in your scripts. Information from these lines is picked up and sent to the trace log. Output from `Write-Host` and `Write-Information` is not captured.

To make sure that output from `Write-Debug`, `Write-Verbose` and similar is written, you should set the corresponding preference to `Continue` in the start of your scripts, i.e.

```powershell
$DebugPreference = 'Continue'
$VerbosePreference = 'Continue'
```
If you want to verify the credentials of the account running your scripts, you can use lines like below for outputting that information -
```powershell
Write-Debug ( [Environment]::UserName )
Write-Debug ( [Environment]::UserDomainName )
Write-Debug ( [Environment]::MachineName )
Write-Debug ( [Security.Principal.WindowsIdentity]::GetCurrent().Name )
```

> *NOTE* - as of version 6.1.0604.2026, `Write-Error` and other non-terminating errors are only written to the trace log and do not stop the run. Use `throw` if an error should stop the run.

***

## Missing Windows PowerShell 5.1
Version 6.x of the MA requires Windows PowerShell 5.1 (`powershell.exe`) on the server, also when PowerShell 7 is selected (see [Installing](Installing#supported-platforms)). If you use PowerShell 7, see [PowerShell 7 Support](PS7--Support#troubleshooting-powershell-7).

***

## Problem: stopped-extension-dll-instantiation
If event logging is enabled (the registry key `HKLM\SOFTWARE\Granfeldt\FIM\ManagementAgents\PowerShell` exists - see [Logging](Logging)), the MA needs an event log source called "PowerShell Management Agent". The PSMA will try to create this, but if enough permissions are not available, you may get this error. Create the source by using the PowerShell command below in an elevated prompt -

```powershell
New-EventLog -Source "PowerShell Management Agent" -LogName Application
```
You can send PSMA script output as Events to the Windows Event Log. See [this example](https://blog.darrenjrobinson.com/sending-granfeldt-powershell-management-agent-events-to-the-windows-application-event-log/) for more information. 

***

## Problem: Wrong or missing PowerShell Execution Policy
Make sure that the FIM/MIM Synchronization Service service account (or the impersonation account, if configured) is able to execute scripts on the server. A hint for doing this is trying to start a PowerShell prompt using RunAs as the service account and make sure that the PowerShell scripts can be executed as that user / in that security context. Also, verify that the PowerShell Script Execution Policy has been configured correctly (see more about using the [Set-ExecutionPolicy Cmdlet here](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/set-executionpolicy)).

The MA starts PowerShell 7 (`pwsh.exe`) with `-ExecutionPolicy Bypass`, so normally the execution policy only matters for Windows PowerShell 5.1. If you have selected PowerShell 7 and ticked 'Use Windows PowerShell 5.1 for Export', it matters for the export script only. Two exceptions:
* An execution policy set through Group Policy always takes precedence, also over `-ExecutionPolicy Bypass`, so it applies to PowerShell 7 as well.
* Windows PowerShell 5.1 and PowerShell 7 store their execution policy separately. Setting it with `Set-ExecutionPolicy` in one does not change the other.

***

## Problem: Process fails to start with impersonation (exit code C0000142)
If impersonation is configured and the trace log shows that the PowerShell process exited with exit code `C0000142`, the impersonation account could not initialize the process. Verify the impersonation domain, username and password, and make sure you are running the latest version of the MA. See [Configuring](Configuring#security-context-and-credentials) for how the MA starts the process with impersonation.

***

## Problem: Unblocking the DLL
Since the Management Agent is a DLL downloaded from the internet, it may become blocked (Blocked File Protection Control). Unblock the downloaded zip file before extracting it (right-click > Properties > Unblock, or use `Unblock-File`). You can read more about this [here](http://web.archive.org/web/20251110045538/http://blog.goverco.com/2011/08/annoying-little-feature-got-me.html).

***

## Problem: Error on schema import
If the Management Agent is unable to properly interpret the schema file, it displays this error -

_Unable to retrieve schema. Error: An anchor attribute defined by the extension must not be of type Reference or Boolean. A multivalued attribute defined by the extension must not be of type Boolean._

This might be a bit confusing. However, often times this is because no anchor is defined. Please see the [schema](Schema) section for more information on how to write a schema script with proper object types.

This error may also occur if the service account can't execute the schema script (see Execution Policy problem).

This error may also occur if the path to the schema script contains spaces. It is recommended to place scripts in a folder path without spaces.

***

## Problem: Objects are missing after import
Only objects of type `Hashtable` are imported. If your import script returns `[ordered]@{}` or `[PSCustomObject]` objects, they are skipped (look for `invalid-object-in-pipeline` in the trace log). Also, attributes that are not defined in the schema for the object type are skipped. See [Import](Import).

***

## Case-sensitivity
When returning attributes from your scripts, please note that the FIM Schema in some cases is case-sensitive; this means that returning an attributename as "samaccountname" is not the same as returning "sAMAccountName". As a general rule, you should use the same casing for all attributenames as you have specified in the schema script. Please note that this is a requirement for the FIM Synchronization Engine, not from the PSMA.

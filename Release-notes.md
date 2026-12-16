This page summarizes the changes in the 6.x releases. Full release notes and downloads are available in the [release section](https://github.com/sorengranfeldt/psma/releases).

## Upcoming: 6.2
Planned for a later release, tracked in the [6.2 milestone](https://github.com/sorengranfeldt/psma/milestone/2). Until then, the known issues are described with workarounds:
* [#40](https://github.com/sorengranfeldt/psma/issues/40): the legacy CSEntryChange export mode (see [Export](Export)).
* [#41](https://github.com/sorengranfeldt/psma/issues/41): .NET Framework 4.8.1 is required (see [Installing](Installing)).
* [#42](https://github.com/sorengranfeldt/psma/issues/42): execution policy is handled differently for Windows PowerShell 5.1 and PowerShell 7 (see [Troubleshooting](Troubleshooting)).

## 6.1.1216.2026
Maintenance release ([6.1.x milestone](https://github.com/sorengranfeldt/psma/milestone/1?closed=1)).
* A schema property name without `|` now gives a clear error that names the property, instead of an `IndexOutOfRangeException` ([#43](https://github.com/sorengranfeldt/psma/issues/43)).
* Empty or invalid script paths give a validation message on the configuration page instead of an exception. The Password Management Script is still required; point it to an empty script if you do not use password management ([#44](https://github.com/sorengranfeldt/psma/issues/44)).
* Help texts on the configuration pages match the documentation; script paths with spaces work ([#48](https://github.com/sorengranfeldt/psma/issues/48)).
* Faster import and export loops, and fixed an anchor attribute name with regex special characters (e.g. `.`) causing other attributes to be skipped on import ([#47](https://github.com/sorengranfeldt/psma/pull/47)).
* Upgrade: replace `Granfeldt.PowerShell.ManagementAgent.dll` and restart the ECMA2Host / MIM Synchronization service. The packaged MA definition only has new help texts, so existing connectors need no reconfiguration.

## 6.1.1112.2026
Stability release for connectors running under ECMA2Host.
* Fixed connector-wide import/export failures ("Not enough memory resources are available to complete this operation") caused by ETW provider registrations leaking in the ECMA2Host process. Applies to all engine combinations.
* Added handle-count tracing when the MA is initialized and disposed.
* Upgrade: replace `Granfeldt.PowerShell.ManagementAgent.dll` and restart the ECMA2Host / MIM Synchronization service. The MA configuration has not changed since 6.1.0604.2026.

## 6.1.0604.2026
* Import results containing `PSCustomObject` values now survive ECMA2Host's AppDomain marshalling ("Type PSCustomObject is not marked as serializable").
* Fixed `CannotUnloadAppDomainException` (0x80131015) on engine teardown under ECMA2Host.
* Non-terminating script errors (e.g. `Write-Error`) no longer abort a run and discard all pipeline output; use `throw` to stop a run.
* New Global Parameter [Use Windows PowerShell 5.1 for Export](PS7--Support#use-windows-powershell-51-for-export).
* `pwsh.exe` child processes skip startup telemetry and update checks.

## 6.0.1050.2025
* Simplified PowerShell engine; all scripts run in a separate PowerShell process (Windows PowerShell 5.1 or PowerShell 7).
* Fixed: characters outside ASCII (such as æ, ø, å, ä, ö, ü) were garbled between the MA and PowerShell 7 in the 6.0.1004–6.0.1030 builds (see [Troubleshooting](Troubleshooting#problem-non-ascii-characters-change-with-powershell-7) and [issue #49](https://github.com/sorengranfeldt/psma/issues/49)).
* Impersonation supported for both Windows PowerShell 5.1 and PowerShell 7.
* **Breaking change**: the object passed to the [password management script](PasswordManagement#the-object-in-the-pipeline) is now a simple PSCustomObject instead of a CSEntry object. Scripts using `$_["attribute"].Value` must be changed to `$_.attribute`.

## 6.0.1030.2025 and earlier 6.0 builds
* Introduced support for PowerShell 7 (see [PowerShell 7 Support](PS7--Support)).
* Known issue: with PowerShell 7, characters outside ASCII are garbled on import and export – fixed in 6.0.1050.
* Bug fixes (see the [release section](https://github.com/sorengranfeldt/psma/releases)).

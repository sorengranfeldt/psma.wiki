This page summarizes the changes in the 6.x releases. Full release notes and downloads are available in the [release section](https://github.com/sorengranfeldt/psma/releases).

## 6.1.1112.2026
Stability release for connectors running under ECMA2Host.
* Fixed connector-wide import/export failures ("Not enough memory resources are available to complete this operation") caused by ETW provider registrations leaking in the ECMA2Host process. Applies to all engine combinations.
* Added handle-count tracing when the MA is initialized and disposed.
* Upgrade: replace `Granfeldt.PowerShell.ManagementAgent.dll` and restart the ECMA2Host / MIM Synchronization service. The MA configuration has not changed since 6.1.0604.2026.

## 6.1.0604.2026
* Import results containing `PSCustomObject` values now survive ECMA2Host's AppDomain marshalling ("Type PSCustomObject is not marked as serializable").
* Fixed `CannotUnloadAppDomainException` (0x80131015) on engine teardown under ECMA2Host.
* Non-terminating script errors (i.e. `Write-Error`) no longer abort a run and discard all pipeline output; use `throw` to stop a run.
* New Global Parameter [Use Windows PowerShell 5.1 for Export](PS7--Support#use-windows-powershell-51-for-export-per-connector-override).
* `pwsh.exe` child processes skip startup telemetry and update checks.

## 6.0.1050.2025
* Simplified PowerShell engine; all scripts run in a separate PowerShell process (Windows PowerShell 5.1 or PowerShell 7).
* Impersonation supported for both Windows PowerShell 5.1 and PowerShell 7.
* **Breaking change**: the object passed to the [password management script](PasswordManagement#the-object-in-the-pipeline) is now a simple PSCustomObject instead of a CSEntry object. Scripts using `$_["attribute"].Value` must be changed to `$_.attribute`.

## 6.0.1030.2025 and earlier 6.0 builds
* Introduced support for PowerShell 7 (see [PowerShell 7 Support](PS7--Support)).
* Bug fixes (see the [release section](https://github.com/sorengranfeldt/psma/releases)).

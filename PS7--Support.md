Starting with version 6.x, the PSMA now supports **both Windows PowerShell 5.1 and PowerShell 7.5+** through a hybrid engine selection system -

- **Windows PowerShell 5.1** (default) - Maintains full backward compatibility and handles all impersonated operations
- **PowerShell 7.5+** - Modern features and better performance for non-impersonated operations

### Hybrid Engine Approach

**IMPORTANT**: PowerShell 7 impersonation is not currently implemented. The PowerShell version is user-selectable in the Connectivity parameters:

- **Windows PowerShell 5.1** (default): Always uses Windows PowerShell 5.1 for all operations, including impersonation
- **PowerShell 7**: Uses PowerShell 7 for operations, but automatically falls back to Windows PowerShell 5.1 when impersonation credentials are configured

This hybrid approach gives you PowerShell 7's modern features and performance when possible, with automatic fallback to Windows PowerShell 5.1 only when impersonation is configured.

Windows PowerShell 5.1 remains the default to ensure compatibility with existing implementations. For detailed information, see [PowerShell Version Support](PowerShell-Version-Support.md).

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

**Synchronization Service account**

- **Impersonate a client after authentication** (`SeImpersonatePrivilege`)
- **Adjust memory quotas for a process** (`SeIncreaseQuotaPrivilege`)
- **Profile single process** (`SeProfileSingleProcessPrivilege`)
- **Back up files and directories** (`SeBackupPrivilege`)
- **Restore files and directories** (`SeRestorePrivilege`)

> Microsoft also requires callers of `LoadUserProfile` to run as LocalSystem or a local administrator. If you use a custom service account, ensure it is a local admin on the PSMA server in addition to holding the rights above.

**Run-as/impersonated account**

- **Adjust memory quotas for a process** (`SeIncreaseQuotaPrivilege`)
- **Profile single process** (`SeProfileSingleProcessPrivilege`)

Assign the rights using the option that suits your environment:

1. **Local Security Policy (standalone or lab machines)**
	- Sign in with local administrator rights and start `secpol.msc`.
	- Navigate to `Security Settings ▸ Local Policies ▸ User Rights Assignment`.
	- Add the synchronization service account to each policy listed above (*Impersonate a client after authentication*, *Adjust memory quotas for a process*, *Profile single process*, *Back up files and directories*, *Restore files and directories*).
	- Add the run-as account to *Adjust memory quotas for a process* and *Profile single process* (you can add both accounts to these policies).
	- Select **OK** and restart the Synchronization Service or sign the accounts out/in so the rights become active.
2. **Group Policy (domain-managed servers)**
	- In the Group Policy Management Console, edit or create a GPO linked to the PSMA server.
	- Go to `Computer Configuration ▸ Windows Settings ▸ Security Settings ▸ Local Policies ▸ User Rights Assignment` and add the accounts to the same policies as above.
	- Force a policy refresh with `gpupdate /target:computer /force` or reboot the server.
3. **Command-line automation (secedit)**
	- Create an INF file (for example `C:\Temp\psma-rights.inf`) with your account names:

	  ```ini
	  [Unicode]
	  Unicode=yes
	  [Version]
	  signature="$CHICAGO$"
	  Revision=1
	  [Privilege Rights]
	  SeImpersonatePrivilege = CONTOSO\MIMSyncSvc
	  SeIncreaseQuotaPrivilege = CONTOSO\MIMSyncSvc, CONTOSO\psma-run
	  SeProfileSingleProcessPrivilege = CONTOSO\MIMSyncSvc, CONTOSO\psma-run
	  SeBackupPrivilege = CONTOSO\MIMSyncSvc
	  SeRestorePrivilege = CONTOSO\MIMSyncSvc
	  ```

	- Apply it with elevated PowerShell or Command Prompt:

	  ```powershell
	  secedit /configure /db C:\Windows\Security\psma-rights.sdb /cfg C:\Temp\psma-rights.inf /areas USER_RIGHTS
	  gpupdate /target:computer /force
	  ```

After the rights are applied, validate them by running `whoami /priv` under **both** identities. The Synchronization Service account should show all five privileges as **Enabled**, and the run-as account should show `SeIncreaseQuotaPrivilege` and `SeProfileSingleProcessPrivilege` as **Enabled**.

References:

- [Impersonate a client after authentication](https://learn.microsoft.com/windows/security/threat-protection/security-policy-settings/impersonate-a-client-after-authentication)
- [Adjust memory quotas for a process](https://learn.microsoft.com/windows/security/threat-protection/security-policy-settings/adjust-memory-quotas-for-a-process)
- [Profile single process](https://learn.microsoft.com/windows/security/threat-protection/security-policy-settings/profile-single-process)
- [Back up files and directories](https://learn.microsoft.com/windows/security/threat-protection/security-policy-settings/back-up-files-and-directories)
- [Restore files and directories](https://learn.microsoft.com/windows/security/threat-protection/security-policy-settings/restore-files-and-directories)
- [LoadUserProfile](https://learn.microsoft.com/en-us/windows/win32/api/userenv/nf-userenv-loaduserprofilew)

### Simplified Configuration

PowerShell 7 configuration is greatly simplified:

1. **Install PowerShell 7** - Use the MSI installer from the [official PowerShell releases page](https://github.com/PowerShell/PowerShell/releases)
2. **Configure the PSMA** - Set PowerShell version to "PowerShell 7" in Connectivity parameters
3. **No additional privileges required** - When PowerShell 7 is selected, operations with impersonation credentials automatically fall back to Windows PowerShell 5.1

When PowerShell 7 is selected as the engine, the PSMA automatically falls back to Windows PowerShell 5.1 only when impersonation credentials are configured.

### Troubleshooting PowerShell 7 Installation

If PowerShell 7 fails to initialize for non-impersonated operations:

**Installation issues:**
1. **Missing PowerShell 7**: Ensure PowerShell 7 is installed using the MSI installer from the [official releases page](https://github.com/PowerShell/PowerShell/releases). Avoid Windows Store or other package managers.

2. **Missing Visual C++ Redistributables**: PowerShell 7 requires the Microsoft Visual C++ Redistributable for Visual Studio 2019 (x64). Download and install from the [Microsoft website](https://support.microsoft.com/help/2977003/the-latest-supported-visual-c-downloads).

3. **PowerShell 7.5+ and .NET 9.0 compatibility**: For maximum compatibility, consider using PowerShell 7.4 LTS which uses .NET 8.0. Download from the [PowerShell releases page](https://github.com/PowerShell/PowerShell/releases/tag/v7.4.6).

4. **PATH environment variable**: Ensure PowerShell 7 is properly added to the system PATH. The default installation path is `C:\Program Files\PowerShell\7\`.

If PowerShell 7 fails to initialize, the PSMA will automatically fall back to Windows PowerShell 5.1 for all operations, ensuring your management agent continues to function normally.
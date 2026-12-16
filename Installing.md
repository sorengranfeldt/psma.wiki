The MA is distributed as a zip file attached to each [release](https://github.com/sorengranfeldt/psma/releases). The zip contains:
* `Granfeldt.PowerShell.ManagementAgent.dll` - the MA itself
* `Granfeldt.PowerShell.ManagementAgent.xml` - the packaged MA definition used by the Synchronization Service Manager
* `Install-PowerShellManagementAgent.ps1` - an install script

## Supported platforms
* **Host**: Microsoft Identity Manager 2016, Forefront Identity Manager 2010 R2 SP1 or later (build 4.1.3508 or later), or the ECMA Connector Host of the Microsoft Entra provisioning agent.
* **Windows Server 2022 or later.** Version 6.x of the MA is built for .NET Framework 4.8.1, which is available for Windows Server 2022 (as a separate install) and Windows Server 2025 (included). .NET Framework 4.8.1 cannot be installed on Windows Server 2019, 2016 or 2012 R2, so version 6.x is not supported there (see [issue #41](https://github.com/sorengranfeldt/psma/issues/41)). See Microsoft's [.NET Framework system requirements](https://learn.microsoft.com/en-us/dotnet/framework/get-started/system-requirements).
* **.NET Framework 4.8.1** must be installed (it is included in Windows Server 2025).
* **Windows PowerShell 5.1** - required, also when the MA is set to use PowerShell 7.
* **PowerShell 7** (optional) - a currently supported release, preferably the latest LTS release. PowerShell 7 itself runs on all the Windows Server versions above; it is the .NET Framework requirement that limits the Windows Server version. See [PowerShell 7 Support](PS7--Support).

> *Known issue* - Many FIM/MIM Synchronization Service servers still run Windows Server 2019 or earlier, where version 6.x cannot be used. Building the MA for an older .NET Framework version (e.g. 4.8, which is available for Windows Server 2012 R2, 2016 and 2019) is tracked in [issue #41](https://github.com/sorengranfeldt/psma/issues/41) and planned for a later release ([milestone 6.2](https://github.com/sorengranfeldt/psma/milestone/2)).
>
> Until then, on Windows Server 2019 or earlier:
> * Use version [5.6.0327.2024](https://github.com/sorengranfeldt/psma/releases/tag/5.6.0327.2024), the latest release built for .NET Framework 4.8. It does not include the changes in 6.x, such as PowerShell 7 support (see [Release notes](Release-notes)).
> * Do not upgrade a server that runs 5.x to 6.x before the server runs Windows Server 2022 or later.
>
> To check which .NET Framework version a server has, run `(Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\NET Framework Setup\NDP\v4\Full').Release`. 533320 or higher means 4.8.1; 528040 to 533319 means 4.8.

## Installing on a FIM/MIM Synchronization Service server
1. Download the latest release zip to the Synchronization Service server, unblock it (right-click > Properties > Unblock, or `Unblock-File`) and extract it.
2. Close the Synchronization Service Manager if it is open.
3. Open an **elevated** PowerShell prompt, go to the extracted folder and run `.\Install-PowerShellManagementAgent.ps1`. Run it from the extracted folder, because it uses relative paths. It copies:
   * `Granfeldt.PowerShell.ManagementAgent.dll` to the `Extensions` folder of the Synchronization Service
   * `Granfeldt.PowerShell.ManagementAgent.xml` to the `UIShell\XMLs\PackagedMAs` folder of the Synchronization Service
4. Start the Synchronization Service Manager and check that you can now create a management agent of type 'PowerShell'.
5. Optionally, enable logging of warnings and errors to the Application Event Log (see [Logging](Logging)).

## Installing under ECMA2Host (Microsoft Entra provisioning agent)
Copy `Granfeldt.PowerShell.ManagementAgent.dll` to the extensions folder of the ECMA Connector Host and configure the connector in the ECMA2Host configuration wizard. See Microsoft's documentation for the ECMA Connector Host for details, and [PowerShell 7 Support](PS7--Support#use-windows-powershell-51-for-export) for performance considerations under ECMA2Host.

## Upgrading
1. Stop the Synchronization Service (or the ECMA2Host service).
2. Replace `Granfeldt.PowerShell.ManagementAgent.dll` in the `Extensions` folder with the one from the new release. Replace the packaged MA XML file too, if the release notes say it has changed.
3. Start the service again.

Check the [Release notes](Release-notes) to see if a release requires changes to the configuration of existing management agents.

> *NOTE* - very old versions (before 5.5.0.3508) were installed with a setup program. If you have such a version installed, uninstall it (Control Panel > Programs and Features) before installing.

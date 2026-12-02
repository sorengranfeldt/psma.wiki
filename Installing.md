The PowerShell Management Agent (MA) is distributed as a zip file attached to each [release](https://github.com/sorengranfeldt/psma/releases). The zip contains the MA DLL (`Granfeldt.PowerShell.ManagementAgent.dll`), the packaged MA definition (`Granfeldt.PowerShell.ManagementAgent.xml`) and an install script (`Install-PowerShellManagementAgent.ps1`). There is no Setup.exe (and there has not been one since build 5.5.0.3508).

## Installing on a FIM/MIM Synchronization Service server
1. Download the latest release zip to your Synchronization Service server, unblock it (right-click > Properties > Unblock, or `Unblock-File`) and extract it.
2. Close any running Synchronization Service Manager instances.
3. Open an **elevated** PowerShell prompt, change directory to the extracted folder and run `.\Install-PowerShellManagementAgent.ps1`. The script must be run from the extracted folder, as it copies the files using relative paths:
   * `Granfeldt.PowerShell.ManagementAgent.dll` to the `Extensions` folder of the Synchronization Service
   * `Granfeldt.PowerShell.ManagementAgent.xml` to the `UIShell\XMLs\PackagedMAs` folder of the Synchronization Service
4. Start the Synchronization Service Manager and verify that you now have the option to create a new Management Agent of type 'PowerShell'.
5. Optionally, enable logging of warnings and errors to the Application Event Log (see [Logging](Logging)). If you do, create the event log source in an elevated PowerShell prompt -

```powershell
New-EventLog -Source "PowerShell Management Agent" -LogName Application
```

## Upgrading
1. Stop the Synchronization Service (or the ECMA2Host service).
2. Replace `Granfeldt.PowerShell.ManagementAgent.dll` in the `Extensions` folder with the one from the new release (and the packaged MA XML file, if the release notes say it has changed).
3. Start the service again.

Check the [Release notes](Release-notes) to see if a release requires any reconfiguration of existing management agents.

> *NOTE* - very old versions (before 5.5.0.3508) were installed with a setup program. If you have such a version installed, remove it through Add/Remove Programs in the Control Panel before installing.

## Installing under ECMA2Host (Microsoft Entra provisioning agent)
When used with the ECMA Connector Host, copy `Granfeldt.PowerShell.ManagementAgent.dll` to the extensions folder of the ECMA Connector Host and configure the connector in the ECMA2Host configuration wizard. Please refer to Microsoft's documentation for the ECMA Connector Host for details. See [PowerShell 7 Support](PS7--Support) for performance considerations under ECMA2Host.

## System Requirements
* Microsoft Identity Manager 2016, or Forefront Identity Manager 2010 R2 Service Pack 1 or later (build 4.1.3508 or later), or the ECMA Connector Host of the Microsoft Entra provisioning agent
* .NET Framework 4.8.1 (version 6.x of the MA is built for .NET Framework 4.8.1, so the server's Windows version must support .NET Framework 4.8.1)
* Windows PowerShell 5.1
* PowerShell 7 (optional) - see [PowerShell 7 Support](PS7--Support)

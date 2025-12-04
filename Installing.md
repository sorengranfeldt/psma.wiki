To install the PowerShell Management Agent (MA) on your FIM/MIM server, all you need is the setup program. The package is a packaged Management Agent.

To install, follow these steps -
1. Download the latest version of the MA to your Synchronization Service server
2. Close any running Synchronization Service Manager instances
3. Run the setup on your FIM Synchronization Service server to install the MA.
> As of build 5.5.0.3508, there is no Setup.exe. Instead, run the included PowerShell script to install.
4. Start the FIM Synchronization Service Manager program and verify that you now have the option to create  a new Management Agent of type 'PowerShell'
5. In an elevated PowerShell prompt, create the event log source using this PowerShell command -

```powershell
New-EventLog -Source "PowerShell Management Agent" -LogName Application
```
> *NOTE* - if you have a previous version of the MA installed, you may have to remove this through Add/Remove Programs in the Control Panel.

## System Requirements
* Microsoft Forefront Identity Manager 2010 R2 Service Pack 1 or later (build 4.1.3508 or later)
* Windows Server 2008 R2 or later
* PowerShell 3.0 or later
* PowerShell 7+ (optional for modern features)
* NET Framework 4.8.1
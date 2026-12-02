The Granfeldt PowerShell Management Agent (MA) lets Microsoft Identity Manager 2016 (MIM) and Forefront Identity Manager 2010 R2 (FIM) connect to any system you can reach from PowerShell. From version 6.x, it can also run under the ECMA Connector Host (ECMA2Host) of the Microsoft Entra provisioning agent.

You write the scripts that define the schema, import objects, export changes and (optionally) handle passwords, and the MA takes care of passing data between your scripts and FIM/MIM. Scripts can run on Windows PowerShell 5.1 (default) or PowerShell 7 (see [PowerShell 7 Support](PS7--Support)).

> *NOTE* - the MA is free, but free support is not available. Please post questions in the community forums (e.g. Microsoft Q&A for Microsoft Identity Manager), where other users of the MA, and occasionally I, can help. Report bugs as [issues on GitHub](https://github.com/sorengranfeldt/psma/issues). If you want to buy support, contact me at soren@granfeldt.dk.

New to the MA? Start with [Getting started](Getting-started), which walks you through a complete MA that reads and writes a CSV file.

**Getting started**
* [Getting started](Getting-started)
* [Installing the MA](Installing)
* [Configuring the MA](Configuring)

**Writing scripts**
* [Schema script](Schema)
* [Import script](Import)
* [Export script](Export)
* [Password management script](PasswordManagement)
* [Script parameters](Script-parameters)
* [PowerShell 7 support](PS7--Support)

**Help**
* [Troubleshooting](Troubleshooting)
* [Logging](Logging)
* [FAQ](FAQ)
* [Samples](Samples)
* [Release notes](Release-notes)

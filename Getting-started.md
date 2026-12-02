This page walks you through a complete, minimal MA that reads and writes users in a CSV file. The example is simple on purpose: once it works, you can replace the CSV code with code for the system you actually want to connect to.

## How the MA works
The MA calls four scripts that you write:

1. The **schema script** tells FIM/MIM which object types and attributes the MA has. It runs when you create the MA and when you refresh the schema.
2. The **import script** reads objects from the connected system and returns one hashtable per object. It runs on import run steps.
3. The **export script** receives the objects that FIM/MIM wants to add, update or delete in the pipeline, writes them to the connected system and returns a status for each one. It runs on export run steps.
4. The **password management script** sets and changes passwords. It is optional, but the file must exist, so we use an empty file here.

After an export, the next import must return the exported objects with the exported values. This is how FIM/MIM confirms that the export succeeded.

## 1. Prepare the files
Make sure the MA is installed (see [Installing](Installing)). Then create the folder `C:\PSMA\CSV` on the Synchronization Service server, and give the Synchronization Service account read and write access to it.

Create the file `C:\PSMA\CSV\users.csv`:

```
Id,FirstName,LastName,Email
1001,Luke,Skywalker,luke@contoso.com
1002,Leia,Organa,leia@contoso.com
```

Create an empty file `C:\PSMA\CSV\Password.ps1`.

## 2. Schema script
`C:\PSMA\CSV\Schema.ps1` defines the object type `person` with the anchor `Id` and three other attributes:

```powershell
param
(
  $Username,
  $Password,
  $Credentials,
  $AuxUsername,
  $AuxPassword,
  $AuxCredentials,
  $ImpersonationDomain,
  $ImpersonationUsername,
  $ImpersonationPassword,
  $ConfigurationParameter
)

[PSCustomObject]@{
  "Anchor-Id|String"   = ""
  "objectClass|String" = "person"
  "FirstName|String"   = ""
  "LastName|String"    = ""
  "Email|String"       = ""
}
```

## 3. Import script
`C:\PSMA\CSV\Import.ps1` reads the CSV file and returns a hashtable for each row. It only supports full imports. Empty values are skipped, because attributes without a value should not be returned.

```powershell
param
(
  $Username,
  $Password,
  $Credentials,
  $AuxUsername,
  $AuxPassword,
  $AuxCredentials,
  $ImpersonationDomain,
  $ImpersonationUsername,
  $ImpersonationPassword,
  $ConfigurationParameter,
  $OperationType,
  $UsePagedImport,
  $PageSize,
  $ImportPageNumber,
  $Schema
)

$csvPath = $ConfigurationParameter['CsvPath']
Write-Debug "importing from $csvPath ($OperationType)"

foreach ($row in Import-Csv -Path $csvPath)
{
  $obj = @{}
  $obj."[ObjectClass]" = "person"
  $obj.Id = $row.Id
  foreach ($name in 'FirstName', 'LastName', 'Email')
  {
    if ($row.$name) { $obj.$name = $row.$name }
  }
  $obj
}
```

No `[DN]` is returned, so the MA uses the anchor value (`Id`) as DN.

## 4. Export script
`C:\PSMA\CSV\Export.ps1` reads the CSV file once per batch, applies the changes and writes the file back. Because the MA exports whole objects, an add and an update can be handled the same way: the row is replaced with the values on the object.

```powershell
param
(
  $Username,
  $Password,
  $Credentials,
  $AuxUsername,
  $AuxPassword,
  $AuxCredentials,
  $ImpersonationDomain,
  $ImpersonationUsername,
  $ImpersonationPassword,
  $ConfigurationParameter,
  $ExportType,
  $ExportPageNumber,
  $Schema
)

BEGIN
{
  $csvPath = $ConfigurationParameter['CsvPath']

  # read the current rows, keyed by Id
  $rows = [ordered]@{}
  foreach ($row in Import-Csv -Path $csvPath)
  {
    $rows[$row.Id] = $row
  }
}

PROCESS
{
  $obj = $_
  $id = $obj.'[DN]'   # the DN is the Id in this MA

  try
  {
    if ($obj.'[ObjectModificationType]' -eq 'Delete')
    {
      $rows.Remove($id)
    }
    else
    {
      # Add or Replace: the object has all attributes that have a value
      $rows[$id] = [PSCustomObject]@{
        Id        = $id
        FirstName = $obj.FirstName
        LastName  = $obj.LastName
        Email     = $obj.Email
      }
    }

    @{
      "[Identifier]" = $obj.'[Identifier]'
      "[ErrorName]"  = "success"
    }
  }
  catch
  {
    @{
      "[Identifier]"  = $obj.'[Identifier]'
      "[ErrorName]"   = "export-error"
      "[ErrorDetail]" = $_.Exception.Message
    }
  }
}

END
{
  # if writing the file fails, the error stops the run step
  # (-NoTypeInformation is needed on Windows PowerShell 5.1; PowerShell 7 ignores it)
  $rows.Values | Export-Csv -Path $csvPath -NoTypeInformation -Encoding UTF8
}
```

## 5. Create the MA
In the Synchronization Service Manager, go to Management Agents, choose **Create** and select the type **PowerShell**. Then:

1. **Connectivity**:
   * **Schema Script**: `C:\PSMA\CSV\Schema.ps1`
   * **Configuration parameters**: `CsvPath=C:\PSMA\CSV\users.csv`
   * Leave the other fields empty, and **PowerShell Version** at `Windows PowerShell 5.1`.
2. **Global Parameters**:
   * **Import Script**: `C:\PSMA\CSV\Import.ps1`
   * **Export Script**: `C:\PSMA\CSV\Export.ps1`
   * **Password Management Script**: `C:\PSMA\CSV\Password.ps1`
3. **Select Object Types**: select `person`.
4. **Select Attributes**: select all attributes.
5. Configure the connector filter, join and projection rules and attribute flows as for any other MA.
6. Create Run Profiles for **Full Import**, **Full Synchronization**, **Delta Synchronization** and **Export**.

## 6. Test it
1. Start [DebugView](https://learn.microsoft.com/en-us/sysinternals/downloads/debugview) with 'Capture Global Win32' enabled, so you can follow the trace log (see [Logging](Logging)).
2. Run **Full Import**. The connector space should now contain two `person` objects with the DNs `1001` and `1002`.
3. Change a value in the metaverse (or let another MA change it) so that an export is pending, and run **Export**. The CSV file is updated.
4. Run **Full Import** again to confirm the export.

To provision new objects to the MA, make sure your provisioning code or synchronization rule sets both the DN and the `Id` attribute to the same value.

## Next steps
* Add delta import support with `$global:RunStepCustomData` (see [Import](Import#delta-imports)).
* Use the credentials and configuration parameters for the real connected system (see [Script parameters](Script-parameters)).
* Read about [Troubleshooting](Troubleshooting) when something does not work as expected.

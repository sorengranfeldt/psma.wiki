The export script writes changes from FIM/MIM to the connected system.

The script is called when a Run Profile with an Export step runs. The pending exports are passed to the script in the pipeline, in batches. The batch size is set on the Run Profile (default 100), so with many pending exports the script is called several times during one export run (see `$ExportPageNumber` below).

The MA exports whole objects ('object replace') and supports full exports. It does not support renames: if the DN of an object changes in FIM/MIM, the change is not exported as a rename.

By default, the export script runs on the PowerShell Version selected for the MA. If the MA uses PowerShell 7 but the export script does not need it, you can run export on Windows PowerShell 5.1 instead, which is faster under ECMA2Host (see [Use Windows PowerShell 5.1 for Export](PS7--Support#use-windows-powershell-51-for-export)).

## Parameters
The export script receives the [parameters passed to all scripts](Script-parameters#parameters-passed-to-all-scripts) (credentials and configuration parameters), and these:
* `$ExportType` - `Full` or `Delta`, depending on the type of export in the Run Profile
* `$ExportPageNumber` - the number of the current call (batch) within the run step. It is **1** on the first call and increases by one for each following call, so you can use it for tasks that should only run once (`if ($ExportPageNumber -eq 1) { ... }`).
* `$Schema` - a PSCustomObject that describes the schema of the MA (see [Schema](Schema#using-the-schema-in-your-scripts-the-schema-parameter))

The export script must handle one or more objects in the pipeline. We recommend this template:

```powershell
PARAM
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
}
PROCESS
{
}
END
{
}
```

> *TIP* - the parameters are passed by name, so declare all of them as in the template. If you add `[CmdletBinding()]` to your script, you must declare all of them; otherwise the script fails with a parameter binding error.

## The objects in the pipeline
Because the MA exports whole objects, each object in the pipeline looks exactly as FIM/MIM expects to read it back in the next import. An object only has the attributes that have a value. If an attribute is defined in the schema for the object type (it is listed in `[AttributeNames]`) but is missing on the object, clear it in the connected system, and do not return it in the next import.

## Simple or complex export objects?
The setting 'Export simple objects' on the Global Parameters page decides which kind of objects the export script receives:

* Ticked (default): PSCustomObjects with the attribute values and some control values (see below). We recommend this.
* Not ticked: CSEntryChange objects (legacy).

> *Known issue* - Since 6.x, scripts run in a separate PowerShell process, so a CSEntryChange object arrives as a _deserialized_ copy: it has properties but no methods, and nested values such as `AttributeChanges` and `ValueChanges` may be converted to strings. Export scripts written for CSEntryChange objects in 5.x or earlier may therefore fail, or export wrong or no values, without a clear error. This is tracked in [issue #40](https://github.com/sorengranfeldt/psma/issues/40) and planned for a later release ([milestone 6.2](https://github.com/sorengranfeldt/psma/milestone/2)). It has not yet been verified on a live server.

On a simple object, each attribute with a value is a property (NoteProperty). Multi-valued attributes are arrays. An attribute without a value is not present on the object. In addition, the object has these control values:

* `[Identifier]` - the GUID (as a string) of the connector space object. Use it when you return the export status for the object (see below).
* `[IdentifierAsGuid]` - the same value as `[Identifier]`, but of type GUID
* `[Anchor]` - the anchor value of the object (empty if the object has no anchor value yet)
* `[DN]` - the DN of the object
* `[RDN]` - the RDN of the object
* `[ObjectType]` - the object type of the object
* `[ObjectModificationType]` - the type of change: `Add`, `Replace` or `Delete`
* `[ChangedAttributeNames]` - the names of the attributes that have changed on the object
* `[AttributeNames]` - the names of all attributes defined in the schema for the object type

### If you use CSEntryChange objects today
We recommend that you change the export script to use simple objects before you upgrade to 6.x. If you have to keep CSEntryChange objects for now:
1. Test the export script on a test server with 6.x before you upgrade production.
2. Write the values your script reads to the trace log, e.g. `Write-Debug ($_.AttributeChanges | Out-String)`, and check that they are the values you expect and not type names or empty strings.
3. Check in the connected system that the exported values are correct.

When you change the script to simple objects, these values replace the ones you read from the CSEntryChange:

| CSEntryChange (legacy) | Simple object |
|---|---|
| `Identifier` | `[Identifier]` (string) or `[IdentifierAsGuid]` |
| `ObjectModificationType` | `[ObjectModificationType]` |
| `ObjectType` | `[ObjectType]` |
| `DN` | `[DN]` (and `[RDN]`) |
| `AnchorAttributes` | `[Anchor]` |
| `ChangedAttributeNames` | `[ChangedAttributeNames]` |
| `AttributeChanges[...].ValueChanges[...].Value` | the attribute as a property, e.g. `$_.mail` (an array for multi-valued attributes) |

Note that a simple object holds the full object with all attribute values, not only the changes: an attribute that is missing should be cleared in the connected system (see above).

## Returning the export status
Return a status for every exported object, so FIM/MIM knows whether the export succeeded. To do so, return a hashtable with these values to the pipeline:

* `[Identifier]` - the `[Identifier]` of the exported object
* `[ErrorName]` - `success` if the export succeeded; otherwise a short error name, e.g. `write-error`
* `[ErrorDetail]` - (optional) a description of the error

> *IMPORTANT* - if a status hashtable has no `[ErrorName]`, the export is reported as failed with the error `unspecified-error`. Always set `[ErrorName]` to `success` for successful exports.

Objects in the pipeline that are not hashtables are ignored. Below is a sample script that returns a status:

```powershell
PARAM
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
}

PROCESS
{
  $DN = $_.'[DN]'
  $Identifier = $_.'[Identifier]'
  $ObjectType = $_.'[ObjectType]'
  $ObjectModificationType = $_.'[ObjectModificationType]'

  try
  {
    # ... code that writes the object to the connected system ...

    @{
      "[Identifier]" = $Identifier
      "[ErrorName]" = "success"
    }
  }
  catch
  {
    @{
      "[Identifier]" = $Identifier
      "[ErrorName]" = "write-error"
      "[ErrorDetail]" = $_.Exception.Message
    }
  }
}

END
{
}
```

If the export script throws a terminating error (e.g. `throw`), the export run step fails. Non-terminating errors (e.g. `Write-Error`) are only written to the trace log and do not stop the export.

## Returning constructed anchors
If the connected system creates the anchor value (e.g. an IDENTITY column in SQL Server), return it in the status hashtable, the same way as an attribute in an import object:

```powershell
@{
  "[Identifier]" = $Identifier
  "[ErrorName]" = "success"
  "<name of anchor attribute>" = <value from the connected system>
}
```

Every key in the status hashtable that is not in brackets is returned to FIM/MIM as an attribute value, so only return the anchor attribute and the control values.

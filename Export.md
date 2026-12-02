The export script is called when a Run Profile with an Export step runs. The pending exports are passed to the script in the pipeline, in batches. The batch size is set on the Run Profile (default 100), so with many pending exports the script is called several times during one export run (see `$ExportPageNumber` below).

The MA exports whole objects ('object replace'), supports full exports and does not support renames: if the DN of an object changes in FIM/MIM, the change is not exported as a rename.

## Choosing the PowerShell engine for export

By default, export operations run under the connector's selected **PowerShell Version** (Windows PowerShell 5.1 or PowerShell 7). If you need PowerShell 7 for import but want export to use Windows PowerShell 5.1 instead (e.g. for the per-event startup performance saving under ECMA2Host), see [Use Windows PowerShell 5.1 for Export](PS7--Support#use-windows-powershell-51-for-export) on the PS7 Support page.

The export script should be able to handle one or more objects sent in the pipeline and the recommended template for the export script is -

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

> *TIP* - the parameters are passed by name. It's recommended to declare all parameters as in the template above. If you add `[CmdletBinding()]` to your script, you must declare all parameters; otherwise the script will fail with a parameter binding error.

The export script is given the following parameters -

* `$Username` - this is the username specified on the management agent
* `$Password` - this is the password specified for the user on the management agent (sent in cleartext, so take appropriate security measures to protect this) 
* `$Credentials` - the username and password above as a PSCredential object (`$null` if username or password is empty)
* `$AuxUsername` - the auxiliary username specified in the Connectivity section of the MA
* `$AuxPassword` - the auxiliary password specified in the Connectivity section of the MA (sent in clear text)
* `$AuxCredentials` - the auxiliary username and auxiliary password above as a PSCredential object (`$null` if username or password is empty)
* `$ImpersonationDomain` - the domain specified in the Impersonation credentials section of the MA
* `$ImpersonationUsername` - the username specified in the Impersonation credentials section of the MA
* `$ImpersonationPassword` - the password specified in the Impersonation credentials section of the MA (sent in clear text)
* `$ConfigurationParameter` - a collection of key/value pairs specified in Configuration parameters for the MA (see [Configuring](Configuring#connectivity-parameters))
* `$ExportType` - this will be either 'Full' or 'Delta' depending on the configured Export Run Profile (this parameter is supported from build 5.5.3501 and later)
* `$ExportPageNumber` - an integer that denotes the current page (batch) number during export operations. It starts at **1** on the first call of the export script in a run step and is incremented for every subsequent call, so it is suitable for initialization tasks only needed on the first call (`if ($ExportPageNumber -eq 1) { ... }`).
* `[$Schema](Schema)` - a PSCustomObject specifying the schema for the MA

All objects are sent in the pipeline as 'object replacements'. This means that you're getting the exported objects exactly as FIM/MIM expects to read them back. Therefore, you'll only get attributes that have values. If an attribute is defined in the schema (listed in `[AttributeNames]`) but is not present on the object, you must clear it (set it to null) in the target system and/or not return it in import. For more information, you can refer to sample scripts and comments within these.

## Simple or complex export objects?
In the configuration for the management agent, you can specify whether you want simple objects or plain connector space objects to be sent to your export script.

If you select the checkbox 'Export simple objects' (default) on the Global Parameters configuration page, the MA populates the export pipeline with objects of type PSCustomObject containing control values. If left unchecked, the export script will receive objects of type CSEntryChange.

> *NOTE* - as of version 6.x, scripts run in a separate PowerShell process, so objects are serialized when passed to the script. If 'Export simple objects' is unchecked, your script receives a _deserialized_ copy of the CSEntryChange object (properties only, no methods, and nested values may be converted to strings). Scripts written for the CSEntryChange object type with earlier versions should be tested carefully; it is recommended to use simple objects.

Opting for simple objects instead of CSEntryChange objects will yield objects of type PSCustomObject, where all existing attributes will be available as note properties (NoteProperty) on the objects. Multi-valued attributes are available as arrays. If an attribute is null (non-existent), it will not be present as a property on the PSCustomObject. Additionally, the simple object will include some control values -

* `[Identifier]` - the GUID (type string) of the connector space object; use this as identifier to return status for export objects
* `[IdentifierAsGuid]` - the same value as `[Identifier]` above; only as type GUID.
* `[Anchor]` - the anchor value of the exported object (empty, if the object does not have an anchor value yet)
* `[DN]` - the DN of the exported object
* `[RDN]` - the RDN of the exported object
* `[ObjectType]` - the object class of the exported object
* `[ChangedAttributeNames]` - a collection of names of the attributes that have changed for this object
* `[AttributeNames]` - a collection of all attribute names defined in the schema for the object type
* `[ObjectModificationType]` - type of change (Add, Replace or Delete)

## Returning status and error messages for export objects
You can return error messages to the FIM/MIM Synchronization Service Manager if an export operation fails for some reason.

Each export object in the pipeline has a control value called `[Identifier]` which is a GUID (as a string). This identifier is used to return a status about the result of an export operation for a specific export object. You return the status by putting a hashtable with the values `[Identifier]`, `[ErrorName]` and (optionally) `[ErrorDetail]` in the pipeline -

* For a successful export, set `[ErrorName]` to `success`.
* For a failed export, set `[ErrorName]` to a short error name and `[ErrorDetail]` to a description of the error.

> *IMPORTANT* - if you return a status hashtable without an `[ErrorName]`, the export is reported as failed with the error 'unspecified-error'. Always set `[ErrorName]` to `success` for successful exports.

Objects in the pipeline that are not hashtables are ignored. Below you can see a sample script that returns a status to FIM/MIM -

```powershell
PARAM (
  $Username,
  $Password,
  $Credentials,
  $ExportType,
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
  
  if ( ...a freak error occurred... )  {
   $obj = @{}
   $obj.Add("[Identifier]", $Identifier)
   $obj.Add("[ErrorName]", "strange-error")
   $obj.Add("[ErrorDetail]", "A little more information about this strange error that occurred")
   $obj
  }
  else  {
    $obj = @{}
    $obj.Add("[Identifier]", $Identifier)
    $obj.Add("[ErrorName]", "success")
    $obj
  }
}

END
{
}
```

Your export script should return a status for every exported object.

If the export script throws a terminating error (i.e. `throw`), the export run step fails. As of version 6.1.0604.2026, non-terminating errors (i.e. `Write-Error`) are only written to the trace log and do not stop the export.

## Returning constructed anchors
If your datasource manages the anchor (i.e. SQL server's IDENTITY column type), you can return this anchor to the MA. On your export return object, simply return the value as a hash table element as you would with an import object, i.e.

```powershell
$obj = @{}
$obj.Add("[Identifier]", $Identifier)
$obj.Add("[ErrorName]", "success")
$obj.Add("<name of anchorid attribute>", <datasource value>)
$obj
```

Please note that every key in the returned hashtable that is not enclosed in brackets is returned to FIM/MIM as an attribute value for the object, so only return the anchor attribute (and control values) in the status object.

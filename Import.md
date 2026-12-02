The role of the import script is to retrieve objects from the data source and pass them to the PowerShell MA / FIM.

This import script runs once for each Run Profile that includes an import step (or several times, if you use [paged imports](#paged-imports)). The script MUST send a hash table (of type `Hashtable`) for each object to the pipeline. The hash table must match the schema of the MA. These objects passed from the script will be handed over to FIM/MIM.

> *IMPORTANT* - only objects of type `System.Collections.Hashtable` are accepted. Other objects in the pipeline, including `[ordered]@{}` (OrderedDictionary), `[PSCustomObject]@{}`, strings and other output from commands that you do not capture, are skipped (a warning `invalid-object-in-pipeline` is written to the trace log). Use `@{}` for your import objects and pipe unwanted output to `Out-Null`.

To see complete implementations of import scripts and potentially discover tips and tricks, you should download some of the sample scripts. You may also find useful information in the [FAQ](FAQ) section.

The import script takes fifteen parameters -
* `$Username` - the username specified in the Connectivity section of the MA
* `$Password` - the password specified in the Connectivity section of the MA (sent in clear text)
* `$Credentials` - the username and password above as a PSCredential object (`$null` if username or password is empty)
* `$AuxUsername` - the auxiliary username specified in the Connectivity section of the MA
* `$AuxPassword` - the auxiliary password specified in the Connectivity section of the MA (sent in clear text)
* `$AuxCredentials` - the auxiliary username and auxiliary password above as a PSCredential object (`$null` if username or password is empty)
* `$ImpersonationDomain` - the domain specified in the Impersonation credentials section of the MA
* `$ImpersonationUsername` - the username specified in the Impersonation credentials section of the MA
* `$ImpersonationPassword` - the password specified in the Impersonation credentials section of the MA (sent in clear text)
* `$ConfigurationParameter` - a collection of key/value pairs specified in Configuration parameters for the MA (see [Configuring](Configuring#connectivity-parameters))
  * Each value should be on a separate line and key and value separated by a comma or equal sign, i.e.
    * Environment=PROD
    * Servername=sx01.contoso.com
  * In your script, you can get a value like this: `$ConfigurationParameter['Environment']`
* `$OperationType` - the value of this parameter is either 'Full' or 'Delta' and depends on the type of import specified in the Run Profile.
* `$UsePagedImport` - a boolean indicating whether or not this is a paged import (supported from version 5)
* `$PageSize` - an integer value specifying how many objects to return if it is a paged import (supported from version 5)
* `$ImportPageNumber` - an integer that signifies the current page number during import operations. It starts at **1** on the first call of the import script in a run step and is incremented for every subsequent call, so it can be utilized for initialization tasks only needed on the first call (`if ($ImportPageNumber -eq 1) { ... }`). Mostly relevant for paged imports (available from version 5.6.0327.2024).
* `[$Schema](Schema)` - a PSCustomObject specifying the schema for the MA

The recommended template for the import script is -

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
  $OperationType,
  $UsePagedImport,
  $PageSize,
  $ImportPageNumber,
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

## Control attributes on import objects
Besides the attribute values, the hash table returned for each object can contain the following control attributes. Control attributes are not case-sensitive and they cannot exist in the schema -

* `[ObjectClass]` (or `objectClass`) - **required**. The object type of the object; this must match an object type defined in the [schema](Schema).
* `[DN]` - value in this will be used as DN. This will appear in Connector Space searches and if you have reference attributes, you must also specify this value for reference objects/values. If you do not specify a DN, the MA uses the anchor value (converted to a string) as the DN. Even if you specify a DN, you must also return a value for the anchor attribute. If the anchor is of type Binary (e.g. an objectGUID as a byte array), always specify a DN; otherwise every object gets the DN `System.Byte[]`.
* `[ChangeType]` (or `changeType`) - only used for delta imports to return deleted objects (see [Delta deletes](#delta-deletes)).
* `[ErrorName]` - if specified on an import object, this is the message that appears in the Synchronization Service Manager. It is recommended to keep this message short, i.e. 'read-error' or 'script-error'.
* `[ErrorDetail]` - if specified, the text here can be found in the details of the error message dialog in the Synchronization Manager.

The anchor attribute (as defined in the schema) is also required on every object.

A sample return hashtable with an import error might look like this -

```powershell
$obj = @{}
$obj.Add("Id", "1")
$obj.Add("[ObjectClass]", "user")
$obj.Add("[DN]", "CN=Luke Skywalker,OU=Normal Users,DC=domain,DC=com")
$obj.Add("sAMAccountName", "LS")
$obj.Add("displayName", "Luke Skywalker")
$obj.Add("[ErrorName]", "read-error")
$obj.Add("[ErrorDetail]", "A permission error occurred during directory read")
$obj
```

If the import object doesn't have any errors, you can skip returning the `[ErrorName]` and `[ErrorDetail]` control attributes. Please note that any value in `[ErrorName]` (including 'success') is treated as an import error for that object, so do not return `[ErrorName]` for successful objects.

You can simplify the construction of the return object (this returns a successful import object) -

```powershell
$obj = @{}
$obj.Id = "1"
$obj."[ObjectClass]" = "user"
$obj."[DN]" = "CN=Luke Skywalker,OU=Normal Users,DC=domain,DC=com"
$obj.sAMAccountName = "LS"
$obj.displayName = "Luke Skywalker"
$obj
```

The MA also handles the following situations -
* If the object is missing `[ObjectClass]`, the object is imported with the error 'missing-objectclass-value'.
* If the object class is not defined in the schema, the object is imported with the error 'invalid-objecttype'.
* If the anchor value is missing, the object is imported with the error 'missing-anchor-value'.
* Attributes that are not defined in the schema for the object type are skipped (an error is written to the trace log).
* Attributes with a `$null` value are skipped.
* For multi-valued attributes, you can return either a single value or an array of values (e.g. `@('a','b')`). Return an array, not a list or other collection type (e.g. `[System.Collections.Generic.List[string]]`), as these are treated as a single value. Use `.ToArray()` or `@(...)` to convert.

## Errors in the import script
If the import script throws a terminating error (i.e. `throw`, a parse error or an error with `-ErrorAction Stop`), the run is stopped. As of version 6.1.0604.2026, non-terminating errors (i.e. `Write-Error` or a cmdlet that writes an error and continues) are written to the trace log only and do NOT stop the run; all objects returned by the script are still imported. If you want an error to stop the run, use `throw`.

## Supporting delta import from your import script
This MA supports delta imports. However, it's up to you as the author of the import script to write code to return either all objects (Full Import) or only changed objects (Delta Import). The expected import type is provided as a parameter ($OperationType) to the import script.

In the import script, you have the option to set the value of the global variable `RunStepCustomData` when returning from the import script (the value is converted to a string). The value of `RunStepCustomData` will be passed back to the import script on next import run and is effectively used as a delta watermark.

When the MA is created, or the server configuration is imported with a new management agent, or a Full Import is performed, then the custom data value is emptied/cleared. The value is only saved if the run step completes normally.

You should set the value of this variable to the delta value of the last imported object, i.e. a directory synchronization cookie if your script imports from a directory (like Active Directory) that supports this or you could set it to the value of a timestamp column from a SQL record if you're returning objects from a SQL database. Maintaining the correct value in this variable is up to the import script.

When setting the `RunStepCustomData` value, it is very important to mark the variable as global; otherwise, FIM/MIM cannot pick up the value and your delta imports won't work correctly, i.e.

```powershell
$global:RunStepCustomData = <your delta value>
```

> *NOTE* - If you are only supporting Full Imports, you do not need to worry about the `RunStepCustomData` value.

## Delta deletes
If you want to support delta imports of deletes, you should add an extra key/value pair to the hash table (object) that you are returning as a 'delete'. The key name should be `[ChangeType]` and the value should be `Delete` and the anchor value and object class should also be included in the hash table returned, i.e.

```powershell
if ($OperationType -eq 'Delta')
{
  #... <code to read objects from datasource> ....
  $Obj = @{}
  if ($MyObject.IsDeleted)
  {
    $Obj.Add('Id', $MyObject.AnchorValue)
    $Obj.Add('[ObjectClass]', 'user')
    $Obj.Add('[ChangeType]', 'Delete')
    $Obj 
  }
  else
  {
    #... <code to return normal object > ...
  }
}
```

If it's a delta delete, you don't have to return any other properties than the anchor, the `[ObjectClass]` and the `[ChangeType]`. For Full Imports, do NOT return deleted objects and do NOT add the `[ChangeType]` value, as this is set to 'Add' by default for non-deletes. `Delete` is the only `[ChangeType]` value that is used; any other value is treated as 'Add'.

## Paged imports
The MA supports paged imports as of version 5. If you tick 'Use paged import' on the Global Parameters page of the MA, then the import script will be called one or more times depending on the number of objects it returns.

The import script is passed a value in the `$PageSize` parameter, which specifies the maximum number of objects that should be returned (you can return fewer if needed). The value passed in `$PageSize` is the page size value from the current Run Profile. If there are more objects to return, you should set the global variable `$MoreToImport` to true and save any needed paging information in the global variable `$PageToken` before returning. As long as the `$MoreToImport` variable is set to true, your import script will be called again.

* `$global:PageToken` - holds paging token and is passed to import script on subsequent import calls. You should use this to keep track of which objects you have returned to the MA/FIM. It is empty on the first call.
* `$global:MoreToImport` - is a boolean that should be set to `$True` if there are more objects to be returned and it should be set to `$False` if the import script has returned the last objects for the import run. For paged imports, this variable must always be set; if it is not set, an error is written to the trace log and the import is ended.

If you choose to support paged imports, it is easier to stop an import run profile.

If paged import is not enabled, the import script is called only once, and all returned objects are handed over to FIM/MIM in batches of the Run Profile page size.

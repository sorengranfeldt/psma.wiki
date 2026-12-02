The import script reads objects from the connected system and returns them to FIM/MIM.

The script runs once for each import run step (or several times, if you use [paged imports](#paged-imports)). It must return one hashtable for each object, and the hashtable must match the schema of the MA.

> *IMPORTANT* - only objects of type `System.Collections.Hashtable` are imported. Everything else in the pipeline is skipped, including `[ordered]@{}` (OrderedDictionary), `[PSCustomObject]@{}`, strings and any output from commands that you do not capture. A warning `invalid-object-in-pipeline` is written to the trace log for each skipped object. Use `@{}` for your import objects, and pipe unwanted output to `Out-Null`.

You may also find useful tips in the [FAQ](FAQ) and the [Samples](Samples).

## Parameters
The import script receives fifteen parameters:
* `$Username` - the username specified in the Connectivity section of the MA
* `$Password` - the password specified in the Connectivity section of the MA (in clear text)
* `$Credentials` - the username and password above as a PSCredential object (`$null` if the username or password is empty)
* `$AuxUsername` - the auxiliary username specified in the Connectivity section of the MA
* `$AuxPassword` - the auxiliary password specified in the Connectivity section of the MA (in clear text)
* `$AuxCredentials` - the auxiliary username and password above as a PSCredential object (`$null` if the username or password is empty)
* `$ImpersonationDomain` - the domain specified in the impersonation section of the MA
* `$ImpersonationUsername` - the username specified in the impersonation section of the MA
* `$ImpersonationPassword` - the password specified in the impersonation section of the MA (in clear text)
* `$ConfigurationParameter` - the key/value pairs specified in Configuration parameters (see [Configuring](Configuring#connectivity-parameters)). Read a value like this: `$ConfigurationParameter['Environment']`
* `$OperationType` - `Full` or `Delta`, depending on the type of import in the Run Profile
* `$UsePagedImport` - `$true` if 'Use paged import' is ticked
* `$PageSize` - the maximum number of objects to return per call in a paged import (the page size of the Run Profile)
* `$ImportPageNumber` - the number of the current call within the run step. It is **1** on the first call and increases by one for each following call, so you can use it for tasks that should only run once (`if ($ImportPageNumber -eq 1) { ... }`). Mostly relevant for paged imports.
* `$Schema` - a PSCustomObject that describes the schema of the MA (see [Schema](Schema#using-the-schema-in-your-scripts-the-schema-parameter))

We recommend this template for the import script:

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

> *TIP* - the parameters are passed by name, so declare all of them as in the template. If you add `[CmdletBinding()]` to your script, you must declare all of them; otherwise the script fails with a parameter binding error.

## Control values on import objects
Besides the attribute values, the hashtable for each object can contain the following control values. Their names are not case-sensitive, and they cannot be used as attribute names in the schema.

* `[ObjectClass]` (or `objectClass`) - **required**. The object type of the object; it must match an object type defined in the [schema](Schema).
* `[DN]` - the DN of the object. The DN appears in Connector Space searches, and you must specify it if other objects refer to this object through reference attributes. If you do not specify a DN, the MA uses the anchor value (converted to a string) as DN. If the anchor is of type Binary (e.g. an objectGUID as a byte array), always specify a DN; otherwise every object gets the DN `System.Byte[]`.
* `[ChangeType]` (or `changeType`) - only used in delta imports, to return deleted objects (see [Delta deletes](#delta-deletes)).
* `[ErrorName]` - marks the object as an import error. The value is the error name shown in the Synchronization Service Manager; keep it short, e.g. `read-error` or `script-error`.
* `[ErrorDetail]` - the error details shown in the error dialog of the Synchronization Service Manager.

The anchor attribute (as defined in the schema) is required on every object, also when you specify a DN.

A simple import object looks like this:

```powershell
$obj = @{}
$obj.Id = "1"
$obj."[ObjectClass]" = "user"
$obj."[DN]" = "CN=Luke Skywalker,OU=Normal Users,DC=domain,DC=com"
$obj.sAMAccountName = "LS"
$obj.displayName = "Luke Skywalker"
$obj
```

An import object with an error looks like this:

```powershell
$obj = @{}
$obj.Id = "1"
$obj."[ObjectClass]" = "user"
$obj."[DN]" = "CN=Luke Skywalker,OU=Normal Users,DC=domain,DC=com"
$obj."[ErrorName]" = "read-error"
$obj."[ErrorDetail]" = "A permission error occurred while reading the directory"
$obj
```

Only return `[ErrorName]` and `[ErrorDetail]` for objects with errors. Any value in `[ErrorName]`, including `success`, marks the object as an import error.

The MA also handles these situations:
* If `[ObjectClass]` is missing, the object is imported with the error `missing-objectclass-value`.
* If the object type is not defined in the schema, the object is imported with the error `invalid-objecttype`.
* If the anchor value is missing, the object is imported with the error `missing-anchor-value`.
* Attributes that are not defined in the schema for the object type are skipped, and an error is written to the trace log.
* Attributes with a `$null` value are skipped.
* For a multi-valued attribute, you can return a single value or an array (e.g. `@('a','b')`). Do not return a list or other collection type (e.g. `[System.Collections.Generic.List[string]]`), as it is treated as a single value. Use `.ToArray()` or `@(...)` to convert it.

## Errors in the import script
If the import script throws a terminating error (e.g. `throw`, a parse error or an error with `-ErrorAction Stop`), the run stops. Non-terminating errors (e.g. `Write-Error`, or a cmdlet that writes an error and continues) are only written to the trace log and do **not** stop the run; all objects returned by the script are still imported. If an error should stop the run, use `throw`.

## Delta imports
The MA supports delta imports, but it is up to your script to return all objects (full import) or only the changed objects (delta import). The `$OperationType` parameter tells the script which type of import the Run Profile asks for.

To keep track of changes between runs, set the global variable `RunStepCustomData` before the script returns. The value is converted to a string, stored by FIM/MIM and passed back to the script in the same variable on the next import. Use it as a watermark, e.g. a directory synchronization cookie or the latest value of a timestamp column in a SQL table. Keeping the value correct is up to your script.

Remember the `global:` scope; otherwise FIM/MIM cannot read the value, and your delta imports will not work:

```powershell
$global:RunStepCustomData = <your delta value>
```

The value is cleared when the MA is created, when a server configuration with a new MA is imported and when a full import runs. It is only saved if the run step completes normally.

If you only support full imports, you can ignore `RunStepCustomData`.

## Delta deletes
To return a deleted object in a delta import, add the control value `[ChangeType]` with the value `Delete`. The object only needs the anchor, `[ObjectClass]` and `[ChangeType]`:

```powershell
if ($OperationType -eq 'Delta')
{
  # ... code to read objects from the connected system ...
  if ($MyObject.IsDeleted)
  {
    $obj = @{}
    $obj.Id = $MyObject.AnchorValue
    $obj."[ObjectClass]" = "user"
    $obj."[ChangeType]" = "Delete"
    $obj
  }
  else
  {
    # ... code to return a normal object ...
  }
}
```

`Delete` is the only `[ChangeType]` value that is used; any other value is treated as an add. In full imports, do not return deleted objects and do not set `[ChangeType]`.

## Paged imports
If you tick 'Use paged import' on the Global Parameters page, the MA can call the import script several times in one run step, so the script can return the objects in pages.

`$PageSize` tells the script the maximum number of objects to return per call (the page size from the Run Profile); the script may return fewer. Before the script returns, it must set these global variables:

* `$global:MoreToImport` - `$true` if there are more objects to return, `$false` when the script has returned the last objects. As long as it is `$true`, the script is called again. It must always be set in paged imports; if it is not, an error is written to the trace log and the import ends.
* `$global:PageToken` - any information the script needs to continue on the next call (e.g. a paging cookie or the last returned key). It is passed back to the script on the next call, and it is empty on the first call.

A paged import is easier to stop while it runs.

If paged import is not ticked, the import script is called once, and the MA passes the returned objects to FIM/MIM in batches of the Run Profile's page size.

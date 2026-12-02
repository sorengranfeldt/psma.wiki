The schema script defines the object types and attributes of the MA. The schema usually follows the connected system that your scripts work with, so you define it yourself, including the anchor attribute of each object type.

The schema script must return one object (a PSCustomObject) for each object type that the MA should support. Each object must have:
* an `objectClass` property, whose value is the name of the object type, and
* exactly one anchor attribute, marked with the prefix `Anchor-`.

Below is a sample schema script that defines the object type `user`. The schema script receives the [parameters passed to all scripts](Script-parameters#parameters-passed-to-all-scripts):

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
$obj = New-Object -Type PSCustomObject
$obj | Add-Member -Type NoteProperty -Name "Anchor-Id|String" -Value 1
$obj | Add-Member -Type NoteProperty -Name "objectClass|String" -Value "user"
$obj | Add-Member -Type NoteProperty -Name "AccountName|String" -Value "SG"
$obj | Add-Member -Type NoteProperty -Name "FirstName|String" -Value "Soren"
$obj | Add-Member -Type NoteProperty -Name "LastName|String" -Value "Granfeldt"
$obj | Add-Member -Type NoteProperty -Name "DisplayName|String" -Value "Soren Granfeldt"
$obj | Add-Member -Type NoteProperty -Name "Description|String" -Value "Standard User"
$obj | Add-Member -Type NoteProperty -Name "ImportOnly-ObjectSID|Binary" -Value 0x10
$obj | Add-Member -Type NoteProperty -Name "ExportOnly-Password|String" -Value 'dummy'
$obj | Add-Member -Type NoteProperty -Name "DateValue|String" -Value (Get-Date)
$obj | Add-Member -Type NoteProperty -Name "JustABoolean|Boolean" -Value $true
$obj | Add-Member -Type NoteProperty -Name "Manager|Reference" -Value 2
$obj | Add-Member -Type NoteProperty -Name "MemberOf|Reference[]" -Value (2,3)
$obj | Add-Member -Type NoteProperty -Name "MyMultiValue|String[]" -Value ("S1", "S2")
$obj
```

You can write the same thing more compactly:

```powershell
[PSCustomObject]@{
  "Anchor-Id|String" = ""
  "objectClass|String" = "user"
  "AccountName|String" = ""
  "DisplayName|String" = ""
  "MemberOf|Reference[]" = ""
}
```

Only the property names matter; the MA does not use the values.

## Property names
The name of each property must be in the form `<name>|<type>`, e.g. `AccountName|String`. The supported types are:
* String
* Integer
* Boolean
* Binary
* Reference

For a multi-valued attribute, add `[]` after the type, e.g. `MemberOf|Reference[]`. An attribute of type Boolean cannot be multi-valued (a restriction of the FIM/MIM synchronization engine).

> *NOTE* - if the type is not one of the types above (e.g. a typo like `Strng`), the attribute is created as type String without any warning. Check the trace log (see [Logging](Logging)) to see how each attribute was interpreted.

Type names, prefixes and the `objectClass` property name are not case-sensitive, so `anchor-id|string` and `objectclass|string` work too.

## Prefixes
* `Anchor-` marks the anchor attribute. Each object type must have exactly one anchor, and it cannot be of type Reference or Boolean.
* `ImportOnly-` and `ExportOnly-` mark an attribute as import-only or export-only, as shown for `ObjectSID` and `Password` in the sample above. You cannot combine the two prefixes, and you cannot use them on the anchor attribute.

The MA removes the prefix from the attribute name, so `Anchor-Id` becomes the attribute `Id`.

## Refreshing the schema
If you change the schema script later, run 'Refresh Schema' on the MA in the Synchronization Service Manager.

## Using the schema in your scripts (the $Schema parameter)
The import and export scripts receive a `$Schema` parameter with a PSCustomObject that describes the schema. You can use it to make your scripts more generic. The schema and password management scripts do not receive it.

The root object has one property for each object type (e.g. `person`). Each of these is a PSCustomObject with the following properties:

* `ObjectType` - the name of the object type
* `PossibleDNComponentsForProvisioning` - a list of components for building DNs
* `Anchors` - a PSCustomObject with one property for each anchor attribute of the object type
* `Attributes` - a PSCustomObject with one property for each attribute of the object type. The anchor attribute is listed here too.

Each anchor and attribute has these properties:

* `Name` - the name of the attribute
* `IsMultiValued` - `True` if the attribute is multi-valued
* `IsAnchor` - `True` if the attribute is the anchor
* `DataType` - the type of the attribute, e.g. `String`
* `AllowedAttributeOperation` - `ImportExport`, `ImportOnly` or `ExportOnly`
* `HiddenByDefault` - not used by ECMA 2.0 management agents

> *NOTE* - because scripts run in a separate PowerShell process, `$Schema` is a deserialized copy. Values such as `DataType` and `AllowedAttributeOperation` may arrive as strings, so compare them as strings, e.g. `$attr.DataType.ToString() -eq 'String'`.

Below is a sample `$Schema` object (shown as XML) for a schema with the object type `person`, the anchor `UserName` and the attributes `FirstName`, `LastName` and `Department`:
```xml
<?xml version="1.0"?>
<Object Type="System.Management.Automation.PSCustomObject">
  <Property Name="person" Type="System.Management.Automation.PSCustomObject">
    <Property Name="ObjectType" Type="System.String">person</Property>
    <Property Name="PossibleDNComponentsForProvisioning" Type="System.Collections.Generic.List`1[System.String]" />
    <Property Name="Anchors" Type="System.Management.Automation.PSCustomObject">
      <Property Name="UserName" Type="Microsoft.MetadirectoryServices.SchemaAttribute">
        <Property Name="Name" Type="System.String">UserName</Property>
        <Property Name="IsMultiValued" Type="System.Boolean">False</Property>
        <Property Name="IsAnchor" Type="System.Boolean">True</Property>
        <Property Name="DataType" Type="Microsoft.MetadirectoryServices.AttributeType">String</Property>
        <Property Name="AllowedAttributeOperation" Type="Microsoft.MetadirectoryServices.AttributeOperation">ImportExport</Property>
        <Property Name="HiddenByDefault" Type="System.Boolean">False</Property>
      </Property>
    </Property>
    <Property Name="Attributes" Type="System.Management.Automation.PSCustomObject">
      <Property Name="FirstName" Type="Microsoft.MetadirectoryServices.SchemaAttribute">
        <Property Name="Name" Type="System.String">FirstName</Property>
        <Property Name="IsMultiValued" Type="System.Boolean">False</Property>
        <Property Name="IsAnchor" Type="System.Boolean">False</Property>
        <Property Name="DataType" Type="Microsoft.MetadirectoryServices.AttributeType">String</Property>
        <Property Name="AllowedAttributeOperation" Type="Microsoft.MetadirectoryServices.AttributeOperation">ImportExport</Property>
        <Property Name="HiddenByDefault" Type="System.Boolean">False</Property>
      </Property>
      <Property Name="Department" Type="Microsoft.MetadirectoryServices.SchemaAttribute">
        <Property Name="Name" Type="System.String">Department</Property>
        <Property Name="IsMultiValued" Type="System.Boolean">False</Property>
        <Property Name="IsAnchor" Type="System.Boolean">False</Property>
        <Property Name="DataType" Type="Microsoft.MetadirectoryServices.AttributeType">String</Property>
        <Property Name="AllowedAttributeOperation" Type="Microsoft.MetadirectoryServices.AttributeOperation">ImportExport</Property>
        <Property Name="HiddenByDefault" Type="System.Boolean">False</Property>
      </Property>
      <Property Name="LastName" Type="Microsoft.MetadirectoryServices.SchemaAttribute">
        <Property Name="Name" Type="System.String">LastName</Property>
        <Property Name="IsMultiValued" Type="System.Boolean">False</Property>
        <Property Name="IsAnchor" Type="System.Boolean">False</Property>
        <Property Name="DataType" Type="Microsoft.MetadirectoryServices.AttributeType">String</Property>
        <Property Name="AllowedAttributeOperation" Type="Microsoft.MetadirectoryServices.AttributeOperation">ImportExport</Property>
        <Property Name="HiddenByDefault" Type="System.Boolean">False</Property>
      </Property>
      <Property Name="UserName" Type="Microsoft.MetadirectoryServices.SchemaAttribute">
        <Property Name="Name" Type="System.String">UserName</Property>
        <Property Name="IsMultiValued" Type="System.Boolean">False</Property>
        <Property Name="IsAnchor" Type="System.Boolean">True</Property>
        <Property Name="DataType" Type="Microsoft.MetadirectoryServices.AttributeType">String</Property>
        <Property Name="AllowedAttributeOperation" Type="Microsoft.MetadirectoryServices.AttributeOperation">ImportExport</Property>
        <Property Name="HiddenByDefault" Type="System.Boolean">False</Property>
      </Property>
    </Property>
  </Property>
</Object>
```

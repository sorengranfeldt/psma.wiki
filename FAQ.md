Answers to questions that come up often.

## How do I return the Active Directory objectGUID as binary?
In the [import script](Import), use the `ToByteArray()` method of the GUID. When the anchor is binary, always set `[DN]` as well:

```powershell
$obj = @{}
$obj.id = $user.objectGUID.ToByteArray()
$obj.'[DN]' = $user.DistinguishedName
$obj.objectClass = "user"
$obj
```

## How do I import photos as binary data?
You may want to import profile photos, e.g. from Active Directory, Microsoft Entra ID or Exchange Online.

In the [schema script](Schema), define a binary attribute for the photo:

```powershell
$obj | Add-Member -Type NoteProperty -Name "workPhoto|Binary" -Value 0x20
```

In the [import script](Import), read the photo as a byte array and return it. This example downloads the photo with a web client ([full example](https://blog.darrenjrobinson.com/how-to-synchronize-users-active-directoryazure-active-directory-photo-using-microsoft-identity-manager/)):

```powershell
$byteImg = $wc.DownloadData($url)
$obj.Add("workPhoto", $byteImg)
```

## How do I convert a SID string from Microsoft Graph to binary?
To join objects between Active Directory and Microsoft Entra ID on the SID, you need the same format on both sides. Microsoft Graph returns the on-premises SID as a string, while Active Directory stores it as binary ([full example](https://blog.darrenjrobinson.com/joining-identities-between-active-directory-and-azure-active-directory-using-microsoft-identity-manager/)):

```powershell
# create a SID object from the SID string, e.g. S-1-5-21-...
$sid = New-Object System.Security.Principal.SecurityIdentifier $user.onPremisesSecurityIdentifier

# copy the binary SID into a byte array
$binarySid = New-Object byte[] ($sid.BinaryLength)
$sid.GetBinaryForm($binarySid, 0)

# return it on the import object
$obj.Add("AADonPremiseSID", $binarySid)
```

## How do I return a multi-valued attribute?
In the [schema script](Schema), add `[]` after the type:

```powershell
$obj | Add-Member -Type NoteProperty -Name "proxyAddresses|String[]" -Value ""
```

In the [import script](Import), return the values as an array. `@(...)` makes sure that you get an array, also when there is only one value:

```powershell
if ($user.proxyAddresses)
{
  $obj.Add("proxyAddresses", @($user.proxyAddresses))
}
```

## How do I find information about the Active Directory domain?
In the [import](Import) and [export](Export) scripts, you can read information about the domain instead of hard-coding it, so the scripts keep working if the environment changes:

```powershell
$rootdse = Get-ADRootDSE
$dc = $rootdse.dnsHostName
$domain = (Get-ADDomain -Server $dc).NetBIOSName
Write-Debug "netbios-domainname $domain"
```

This reads the root DSE of the forest, takes the DNS name of the domain controller that answered, and uses it to read the NetBIOS name of the domain.

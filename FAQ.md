This page is constantly changing and will just show a few tips and tricks about the questions that I get asked a lot or even myself cannot always remember how to do.

## Returning Active Directory objectGuid as a binary
In your [Import](import) scripts, you may want to use the Active Directory GUID as a binary which I often do for import scripts. I tend to use the ToByteArray() .NET function available on the GUID object in .NET

```powershell
$obj = @{}
$obj.id = $user.objectguid.tobytearray()
$obj.'[DN]' = $user.distinguishedname
$obj.objectClass = "user"
$obj
```

## Storing photos as binary data 
On a PowerShell MA you may need to import user profile photos from Active Directory, Azure Active Directory, Exchange Online.

In your [Schema](schema) script, you will need a binary attribute to store the photo in.

```powershell
$obj | Add-Member -Type NoteProperty -Name "workPhoto|Binary" -Value 0x20 
```

In your [Import](import) script, you will need to retrieve and store the photo.
The following is getting a photo in binary format using a webclient for a user from Azure AD. 
[Full example](https://blog.darrenjrobinson.com/how-to-synchronize-users-active-directoryazure-active-directory-photo-using-microsoft-identity-manager/) 

```powershell
$byteImg = $wc.DownloadData($url)
$obj.Add("workPhoto",$byteImg)
```

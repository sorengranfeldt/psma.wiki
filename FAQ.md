This page is constantly changing and will just show a few tips and tricks about the questions that I get asked a lot or even myself cannot always remember how to do.

## Returning Active Directory objectGuid as a binary
This is how to return the value of the Active Directory GUID as a binary which I often do for import scripts. Use the ToByteArray() .NET function available on the GUID object in .NET

```powershell
$obj = @{}
$obj.id = $user.objectguid.tobytearray()
$obj.'[DN]' = $user.distinguishedname
$obj.objectClass = "user"
$obj
```
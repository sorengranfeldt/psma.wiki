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
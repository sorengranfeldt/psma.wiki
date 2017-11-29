# WORK IN PROGRESS
This sample page is currently being written

## Import script with delta support
```powershell
param
(
	$username = "",
	$password = "",
	$operationtype = "Full",
	[bool] $usepagedimport,
	$PageSize
)
import-module ActiveDirectory

$debugpreference = "Continue"

$rootdse = Get-ADRootDSE
$dc = $rootdse.dnsHostName
$newusn = $rootdse.highestCommittedUSN
$filename = "C:\FIM\psma-homedir\_lastusn.$dc.txt"
write-debug "dc: $dc"

if ( test-path $filename )
{
	$oldusn = (get-content $filename) 
}
else
{
	$oldusn = 0
}

if ( $operationtype -eq "Full" )
{
	$oldusn = 0
}
write-debug "oldusn: $oldusn"
write-debug "newusn: $newusn"
$users = Get-ADUser -Server $dc -Filter {(samaccountname -like "dkjl*") -and(usnChanged -gt $oldusn)} -Properties "mail", "samaccountname", "homedirectory", "homedrive", "employeenumber", "useraccountcontrol", "extensionAttribute1", "extensionAttribute2", "usnChanged", "objectguid", "objectSid", "isdeleted" -SearchScope Subtree -SearchBase "DC=cpcorp,DC=net"

if ( $users )
{
	# the MASchemaProperties are the properties that this script will return to FIM on objects found
	$maschemaproperties = @( "objectguidstring", "distinguishedname", "homedirectory", "homedrive", "samaccountname" )
	
	foreach ($user in $users)
	{
		# we always add objectGuid and objectClass to all objects
		$obj = @{}
		$obj.id = $user.objectguid.tobytearray()
		$obj."[DN]" = $user.distinguishedname
		$obj.objectClass = "person"
		$obj.objectguidstring = $user.objectguid.tostring()
		$obj.objectsidstring = $user.objectSid.tostring()
		
		# check control attributes
		if ( $user.extensionAttribute1 ) { $obj.e1directory = $user.extensionAttribute1 }
		if ( $user.extensionAttribute4 ) { $obj.citrixdirectory = $user.extensionAttribute4 }
		
		$maschemaproperties | foreach-object `
		{
			if ( $user.$_ )
			{
				$obj.$_ = $user.$_
			}
		}
		
		#if ($obj.'[DN]' -match '(OU=Personale Brugere|OU=Andre brugere|OU=REGSJBrugere-Inactive)')
		#{
			write-verbose "returning $($obj.samaccountname)"
			$obj
		#}
		#else
		#{
		#	write-verbose "skipping not moved user $($obj.samaccountname)"
		#}
	}
}

# lastly write new high usn
$newusn | out-file $filename

$global:runstepcustomdata = $newusn
```
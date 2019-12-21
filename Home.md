Welcome to the glcamboni.github.io wiki!  
aaa  
aaa  
`aa  
aa  
aa  
`

`#Install-Module -Name MSOnline
$usr_admin = 'admin@cxxx.onmicrosoft.com'
$Msolcred = Get-credential
Connect-MsolService -Credential $MsolCred
#get-msoluser
Get-MsolDomain
#attendere circa 72 ore
Set-MsolDirSyncEnabled –EnableDirSync $false
(Get-MSOLCompanyInformation).DirectorySynchronizationEnabled`

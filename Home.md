> [!WARNING]  
> # Remove Manually Installed Versions First
> If a previous version of the extension was installed manually (by copying files into the SSMS Extensions directory), it must be removed before installing the `.vsix` package. Failing to do this can cause the installer to detect the extension incorrectly or prevent the new version from loading.

# Installation

1. Download the `.zip` file from the most recent published [release](https://github.com/Axial-SQL/AxialSqlTools/releases).
2. Extract the archive to a local folder, for example your Desktop.
3. Run `AxialSqlTools.vsix`.
4. Follow the installer prompts.

No administrative permissions are required.

After installation, the extension is located in:

```
# When installed by an administrator:
C:\Program Files\Microsoft SQL Server Management Studio 22\Release\Common7\IDE\Extensions
# When installed by a user without administrator permissions:
C:\Users\<user>\AppData\Local\Microsoft\SSMS\22.0_<id>\Extensions
```

### Installation Screenshots

<img width="436" height="332" alt="image" src="https://github.com/user-attachments/assets/fd8226a1-6dea-404a-bad2-495317294775" />
<img width="436" height="332" alt="image" src="https://github.com/user-attachments/assets/e90e1427-ec6c-45fd-9fbb-99bf13c4ad37" />


# Removal

To uninstall the extension:

1. Open PowerShell.
2. Navigate to the SSMS IDE directory:

```
cd "C:\Program Files\Microsoft SQL Server Management Studio 22\Release\Common7\IDE"
```

3. Run the following command:

``` powershell
.\VSIXInstaller.exe /u:AxialSqlTools
```

### Removal Screenshot
<img width="436" height="332" alt="image" src="https://github.com/user-attachments/assets/7da73bb1-3380-4e03-a028-5004234dceab" />

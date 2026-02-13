# Installation

1. Download the `.zip` file from the most recent published [release](https://github.com/Axial-SQL/AxialSqlTools/releases).
2. Extract the archive to a local folder, for example your Desktop.
3. Run `AxialSqlTools.vsix`.
4. Follow the installer prompts.

No administrative permissions are required.

After installation, the extension is located in:

```
C:\Users\<user>\AppData\Local\Microsoft\SSMS\22.0_<id>\Extensions
```

### Installation Screenshots

<img width="436" height="332" alt="image" src="https://github.com/user-attachments/assets/fd8226a1-6dea-404a-bad2-495317294775" />
<img width="436" height="332" alt="image" src="https://github.com/user-attachments/assets/e90e1427-ec6c-45fd-9fbb-99bf13c4ad37" />

### Install for all users

Run VS Installer in elevated PowerShell session following similar steps:

```powershell
cd "C:\Program Files\Microsoft SQL Server Management Studio 22\Release\Common7\IDE"
.\VSIXInstaller.exe /admin "C:\<path to vsix>\AxialSqlTools.vsix"
```

The extension will be installed in `C:\Program Files\Microsoft SQL Server Management Studio 22\Release\Common7\IDE\Extensions` folder.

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

# Remove it for all users
#.\VSIXInstaller.exe /admin /u:AxialSqlTools
```

### Removal Screenshot
<img width="436" height="332" alt="image" src="https://github.com/user-attachments/assets/7da73bb1-3380-4e03-a028-5004234dceab" />

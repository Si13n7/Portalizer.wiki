## Quick Description:
There are many different environment variables that can be used in **_[[Configurator]].exe_**.

***

### Global Environment Variables:

| Variable  | Default Path | Recommendation |
| :--- | :--- | :--- |
| `%AllUsersProfile%` | C:\ProgramData | Favor `%ProgramData%` |
| `%AppData%` | C:\Users\USERNAME\AppData\Roaming | |
| `%CommonProgramFiles%` | C:\Program Files\Common Files | |
| `%CommonProgramFiles(x86)%` | C:\Program Files (x86)\Common Files | Favor `%CommonProgramFilesX86%` |
| `%CommonProgramW6432%` | C:\Program Files\Common Files | Favor `%CommonProgramFiles%` |
| `%HomeDrive%` | C: | Favor `%SystemDrive%` |
| `%LocalAppData%` | C:\Users\USERNAME\AppData\Local | |
| `%OneDrive%` | C:\Users\USERNAME\OneDrive | |
| `%ProgramData%` | C:\ProgramData | |
| `%ProgramFiles%` | C:\Program Files | |
| `%ProgramFiles(x86)%` | C:\Program Files (x86) | Favor `%ProgramFilesX86%` |
| `%ProgramW6432%` | C:\Program Files | Favor `%ProgramFiles%` |
| `%Public%` | C:\Users\Public | |
| `%SystemDrive%` | C: | |
| `%SystemRoot%` | C:\Windows | Favor `%WinDir%` |
| `%Temp%` | C:\Users\USERNAME\AppData\Local\Temp | |
| `%Tmp%` | C:\Users\USERNAME\AppData\Local\Temp | Favor `%Temp%` |
| `%UserProfile%` | C:\Users\USERNAME | |
| `%WinDir%` | C:\Windows | |

***

### Internal Environment Variables:

| Variable  | Default Path | Recommendation |
| :--- | :--- | :--- |
| `%ApplicationData%` | C:\Users\USERNAME\AppData\Roaming | Favor `%AppData%` |
| `%CDBurning%` | C:\Users\USERNAME\AppData\Local\Microsoft\Windows\Burn\Burn | |
| `%CommonAdminTools%` | C:\ProgramData\Microsoft\Windows\Start Menu\Programs\Administrative Tools | |
| `%CommonApplicationData%` | C:\ProgramData | |
| `%CommonDesktopDirectory%` | C:\Users\Public\Desktop | |
| `%CommonDocuments%` | C:\Users\Public\Documents | |
| `%CommonMusic%` | C:\Users\Public\Music | |
| `%CommonPictures%` | C:\Users\Public\Pictures | |
| `%CommonProgramFilesX86%` | C:\Program Files (x86)\Common Files | |
| `%CommonPrograms%` | C:\ProgramData\Microsoft\Windows\Start Menu\Programs | |
| `%CommonStartMenu%` | C:\ProgramData\Microsoft\Windows\Start Menu | |
| `%CommonStartup%` | C:\ProgramData\Microsoft\Windows\Start Menu\Programs\Startup | |
| `%CommonTemplates%` | C:\ProgramData\Microsoft\Windows\Templates | |
| `%CommonVideos%` | C:\Users\Public\Videos | |
| `%Cookies%` | C:\Users\USERNAME\AppData\Local\Microsoft\Windows\INetCookies | |
| `%CurDir%` | Full directory name of the currently executing file. | |
| `%CurrentDir%` | Full directory name of the currently executing file. | Favor `%CurDir%` |
| `%Desktop%` | C:\Users\USERNAME\Desktop | |
| `%DesktopDirectory%` | C:\Users\USERNAME\Desktop | Favor `%Desktop%` |
| `%Favorites%` | C:\Users\USERNAME\Favorites | |
| `%Fonts%` | C:\Windows\Fonts | |
| `%History%` | C:\Users\USERNAME\AppData\Local\Microsoft\Windows\History | |
| `%InternetCache%` | C:\Users\USERNAME\AppData\Local\Microsoft\Windows\INetCache | |
| `%LocalApplicationData%` | C:\Users\USERNAME\AppData\Local | Favor `%LocalAppData%` |
| `%MyDocuments%` | C:\Users\USERNAME\Documents | |
| `%MyMusic%` | C:\Users\USERNAME\Music | |
| `%MyPictures%` | C:\Users\USERNAME\Pictures | |
| `%MyVideos%` | C:\Users\USERNAME\Videos | |
| `%NetworkShortcuts%` | C:\Users\USERNAME\AppData\Roaming\Microsoft\Windows\Network Shortcuts | |
| `%Personal%` | C:\Users\USERNAME\Documents | |
| `%PrinterShortcuts%` | C:\Users\USERNAME\AppData\Roaming\Microsoft\Windows\Printer Shortcuts | |
| `%ProgramFiles%` | C:\Program Files | |
| `%ProgramFilesX86%` | C:\Program Files (x86) | |
| `%Programs%` | C:\Users\USERNAME\AppData\Roaming\Microsoft\Windows\Start Menu\Programs | |
| `%Recent%` | C:\Users\USERNAME\AppData\Roaming\Microsoft\Windows\Recent | |
| `%Resources%` | C:\Windows\Resources | |
| `%SendTo%` | C:\Users\USERNAME\AppData\Roaming\Microsoft\Windows\SendTo | |
| `%StartMenu%` | C:\Users\USERNAME\AppData\Roaming\Microsoft\Windows\Start Menu | |
| `%Startup%` | C:\Users\USERNAME\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup | |
| `%System%` | C:\Windows\System32 | |
| `%SystemX86%` | C:\Windows\SysWOW64 | |
| `%Templates%` | C:\Users\USERNAME\AppData\Roaming\Microsoft\Windows\Templates | |
| `%Windows%` | C:\Windows | Favor `%WinDir%` |

***

### Special Environment Variables:

Sometimes it can be useful to change the path format.

It's possible to change the used directory separator, and the number of separators between the path levels.

**Usage:**

`%VariableName:KeyNumber%`

**Examples:**

| Variable  | Output | Description |
| :--- | :--- | :--- |
| `%Temp:2%` | C:\\\Users\\\USERNAME\\\AppData\\\Local\\\Temp | `%Temp%` with multiple directory separators |
| `%Temp:Alt%` | C:/Users/USERNAME/AppData/Local/Temp | `%Temp%` with alternate directory separators |
| `%Temp:Alt4%` | C:////Users////USERNAME////AppData////Local////Temp | `%Temp%` with multiple alternate directory separators |

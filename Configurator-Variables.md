## Quick Description:

Configurator handles **_Config.dat_** files that set the portalize profile settings for the launcher.

***

## Variables:

* [AppDir](#appdir--appdir64)
* [AppDir64](#appdir--appdir64)
* [AppPath](#apppath--apppath64)
* [AppPath64](#apppath--apppath64)
* [AppWaitFull](#appwaitfull)
* [DefReg](#defreg-defreg32--defreg64)
* [DefReg32](#defreg-defreg32--defreg64)
* [DefReg64](#defreg-defreg32--defreg64)
* [[DefSettingsDir]]
* [[DirMap]]
* [[DirMap32]]
* [[DirMap64]]
* [[DirMapApp]]
* [[DirMapApp32]]
* [[DirMapApp64]]
* [[ExternAttributes]]
* [[FileMap]]
* [[FileMap32]]
* [[FileMap64]]
* [[FileMapSimple]]
* [[FileSecureMap]]
* [[FileSecureMap32]]
* [[FileSecureMap64]]
* [[ForceReg]]
* [[ForceReg32]]
* [[ForceReg64]]
* [[IgnoredProcesses]]
* [[RegKeys]]
* [[RegKeys32]]
* [[RegKeys64]]
* [[RmDirs]]
* [[RmDirs32]]
* [[RmDirs64]]
* [[RmReg]]
* [[RmReg32]]
* [[RmReg64]]
* [[RmRegKeys]]
* [[RmRegKeys32]]
* [[RmRegKeys64]]
* [[SettingsDir]]
* [[UpdaterPath]]
* [[UpdaterPath64]]

***

### AppDir & AppDir64

The directory name of the portable application.

* `AppDir` is used for the 32-bit Launcher/Updater
* `AppDir64` is used for the 64-bit Launcher/Updater

It's recommended to use the [internal environment variable](https://github.com/Si13n7/Portalizer/wiki/Environment-Variables#internal-environment-variables-recommended-for-all-path-settings) **`%CurDir%`** to define the application directory name.

**Examples:**

|  | Value |
| --- | --- |
| **Launcher** | `%CurDir%\App\Name` |
| **Updater** | `%CurDir%\Name` |

***

### AppPath & AppPath64

The full path to the portable application executable.

* `AppPath` is used for the 32-bit Launcher/Updater
* `AppPath64` is used for the 64-bit Launcher/Updater

It's recommended to use the [internal environment variable](https://github.com/Si13n7/Portalizer/wiki/Environment-Variables#internal-environment-variables-recommended-for-all-path-settings) **`%CurDir%`** to define the application path.

**Examples:**

|  | Value |
| --- | --- |
| **Launcher** | `%CurDir%\App\Name\file.exe` |
| **Updater** | `%CurDir%\Name\file.exe` |

***

### AppWaitFull

Determines how to wait for running processes. The launcher waits for all running processes through the portable applications before starting the cleanup routines. To detect the associated processes, some checks are required where the launcher searches for all executables in the [AppDir](#appdir--appdir64) directory and compares all files with the list of running processes. The `AppWaitFull` variable determines how executables and processes are compared.

* `True` to compare full file paths
* `False` to compare only filenames **_(Default)_**
* `Null` to wait only for the first started application

***

### DefIni

The default launcher settings.

**Example:**
```ini
; INI file format:
; https://en.wikipedia.org/wiki/INI_file
[Settings]

; True to hide TeamSpeak on the Windows taskbar; otherwise, False.
HideInTaskBar=False

; Set start arguments that are used when the portable application
; creates a new instance. Options: https://is.gd/VI6Sd6; Please
; note that "{0}" is required to allow command-line arguments.
StartArguments={0}

; Sets the window state of TeamSpeak. Options: ShowMinimized,
; Minimize, ShowMaximized, Maximize, ShowNoActivate, ShowNormal,
; and more, see: https://git.io/vNpAw#L1040
WindowState=ShowNormal

; The window title is used to improve the usage of HideInTaskBar
; and WindowState.
WindowTitle=Notepad

; This parameter is used for the Portable Apps Suite.
[Associations]
FileTypes=ini,txt

; Support for Redistributable Packages.
[Redist]
```

***

### DefReg, DefReg32 & DefReg64

The default registry settings of the portable application.

**Available Format Variables:**

| Var. | Value|
|-----:|:--------------------------------------------|
|  {0} | `%CurDir%\App\Name` |
|  {1} | `%CurDir%\App\Name\file.exe` |
|  {2} | `%CurDir%\Data` |
|  {3} | `%CurDir%\\App\\Name` |
|  {4} | `%CurDir%\\App\\Name\\file.exe` |
|  {5} | `%CurDir%\\Data` |
|  {6} | `%CurDir%/App/Name` |
|  {7} | `%CurDir%/App/Name/file.exe` |
|  {8} | `%CurDir%/Data` |
|  {9} | `%CurDir%//App//Name` |
|  {10} | `%CurDir%//App//Name//file.exe` |
|  {11} | `%CurDir%//Data` |

_(`%CurDir%` represents the current directory name)_

Please note that [global environment variables](https://github.com/Si13n7/Portalizer/wiki/Environment-Variables#global-environment-variables-recommended-for-all-path-settings) are supported as well.

**Example:**
```ini
[HKEY_CURRENT_USER\Software\AppName]
"Var1"=dword:00000000
"Var2"=dword:00000001
"Var3"=dword:00000002
"Var4"="Hello World!"
"Var5"="{0}\\Output"
"Var6"="{7}"
```
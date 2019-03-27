### Quick Description:
There are many different variables that can be used in **_[[Configurator]].exe_**.

***

### Variables:

* [AppDir](#appdir)
* [AppPath](#apppath)
* [AppWaitDirs](#appwaitdirs)
* [AppWaitFull](#appwaitfull)
* [DefIni](#defini)
* [DefReg](#defreg)
* [DefSettingsDir](#defsettingsdir)
* [DirMap](#dirmap)
* [DirMapApp](#dirmapapp)
* [ElevateFirst](#elevatefirst)
* [ExternAttributes](#externattributes)
* [FileMap](#filemap)
* [FileMapSimple](#filemapsimple)
* [FileSecureMap](#filesecuremap)
* [ForceReg](#forcereg)
* [IgnoredProcesses](#ignoredprocesses)
* [RegKeys](#regkeys)
* [RmDirs](#rmdirs)
* [RmReg](#rmreg)
* [RmRegKeys](#rmregkeys)
* [SettingsDir](#settingsdir)
* [UpdaterPath](#updaterpath)

***

### AppDir

The directory name of the portable application.

**Variables:**

* `AppDir` is used for 32-bit
* `AppDir64` is used for 64-bit

**Usage:**

```php
%CurDir%\App\Name
```

It's recommended to use the [internal environment variable](https://github.com/Si13n7/Portalizer/wiki/Environment-Variables#internal-environment-variables) **`%CurDir%`** to define the application directory name.

***

### AppPath

The full path to the portable application executable.

**Variables:**

* `AppPath` is used for 32-bit
* `AppPath64` is used for 64-bit

**Usage:**

```php
%CurDir%\App\Name\file.exe
```

It's recommended to use the [internal environment variable](https://github.com/Si13n7/Portalizer/wiki/Environment-Variables#internal-environment-variables) **`%CurDir%`** to define the application path.

***

### AppWaitDirs

An extended list of directories that can be used to search for running processes for the Wait for Exit routines.

**Usage:**
```php
%AppData%\ExampleDir
%LocalAppData%\ExampleDir
%ProgramData%\ExampleDir
```

Please note that this option is ignored if [AppWaitFull](#appwaitfull) is `Null`.

For more information see: [AppWaitFull](#appwaitfull).

***

### AppWaitFull

Determines how to wait for running processes. The launcher waits for all running processes through the portable applications before starting the cleanup routines. To detect the associated processes, some checks are required where the launcher searches for all executables in related directories and compares all files with the list of running processes.

The `AppWaitFull` variable determines how to search for executables, and how processes are compared.

**Usage:**

* `Extended` to search in all related directories for executables to compare full file paths
* `True` to search in [AppDir](#appdir--appdir64), [SettingsDir](#settingsdir), and in all directories of [AppWaitDirs](#appwaitdirs) for executables to compare full file paths
* `False` to search in [AppDir](#appdir--appdir64), [SettingsDir](#settingsdir), and in all directories of [AppWaitDirs](#appwaitdirs) for executables to compare only filenames **_(Default)_**
* `Null` to wait only for the [AppPath](#apppath) processes and compare only the filename

***

### DefIni

The default launcher settings.

**Usage:**

```ini
; INI file format:
; https://en.wikipedia.org/wiki/INI_file
[Settings]

; True to force the portable application to start as elevated
; user; otherwise, False.
ForceAdmin=False

; True to force the portable application to start as non-elevated
; user; otherwise, False. This option is ignored if the launcher
; is started without higher privileges.
ForceNonAdmin=False

; True to hide the portable application on the Windows taskbar;
; otherwise, False.
HideInTaskBar=False

; Set start arguments that are used when the portable application
; creates a new instance. Please note that "{0}" stands for user
; specified command line arguments and "{0}" is needed if you want
; to allow them in general.
StartArguments={0}

; Sets the window state of portable application.
; Options: ShowMinimized, ShowMaximized, ShowNormal
; For more information see: https://git.io/fjUQu
WindowState=ShowNormal

; The window title is used to precise the usage of HideInTaskBar
; and WindowState.
WindowTitle=Notepad

; This parameter is used for the Port-Able Apps Suite.
[Associations]
FileTypes=ini,txt

; Support for Redistributable Packages.
[Redist]
```

***

### DefReg

The default registry settings for the portable application.

**Variables:**

* `DefReg` is used for 32-bit and 64-bit
* `DefReg32 ` is used for 32-bit
* `DefReg64` is used for 64-bit

Please note that all [environment variables](https://github.com/Si13n7/Portalizer/wiki/Environment-Variables) are supported.

**Usage (INI file format):**

```ini
; INI file format:
; https://en.wikipedia.org/wiki/INI_file
; Each INI entry requires a unique section name
[Example001]

; The key path in which the entry value pair should be set
Key=HKCU\Software\ExampleKey

; The entry name for which the value should be set
Entry=ExampleEntry1

; The value to be set
Value=1

; The value kind with the value should be set.
; Options: Binary, DWord, ExpandString, MultiString, QWord,
; String, Unknown, None
Kind=DWord

; True to delete the key when the app is closed; otherwise,
; Entry to delete only the entry when the app is closed; or,
; False to do nothing when the app is closed; Please note
; that False is the default value, even if Temp is undefined.
Temp=False

; Second INI entry example
[Example002]
Key=HKCU\Software\ExampleKey
Entry=ExampleEntry2
Value=%CurDir%\Data\ExampleDir
Kind=String
```

**Usage (REG file format):**

```ini
[HKEY_CURRENT_USER\Software\ExampleKey]
"ExampleEntry1"=dword:00000001
"ExampleEntry2"="%CurDir:2%\\Data\\ExampleDir"
```

Please note that [special environment variables](https://github.com/Si13n7/Portalizer/wiki/Environment-Variables#special-environment-variables) are required for the REG file format to get the same result.

***

### DefSettingsDir

The directory name that contains the default settings for the portable application.

**Recommended:** `%CurDir%\App\_DefSettings`

For more information see: [SettingsDir](#settingsdir)

***

### DirMap

The directories to be redirected to `%CurDir%\Data\Environment`.

It's recommended to use `DirMap` for caches, profiles, and program settings.

**Variables:**

* `DirMap` is used for 32-bit and 64-bit
* `DirMap32` is used for 32-bit
* `DirMap64` is used for 64-bit

**Usage:**
```php
%AppData%\ExampleDir
%LocalAppData%\ExampleDir
%ProgramData%\ExampleDir
```

Please note that all [environment variables](https://github.com/Si13n7/Portalizer/wiki/Environment-Variables) are supported.

***

### DirMapApp

The directories to be redirected to `%CurDir%\App\_Environment`.

It's recommended to use `DirMapApp` for driver, services, and something like that.

**Variables:**

* `DirMapApp` is used for 32-bit and 64-bit
* `DirMapApp32` is used for 32-bit
* `DirMapApp64` is used for 64-bit

**Usage:**
```php
%CommonProgramFiles%\ExampleDir
%System%\ExampleDir
```

Please note that all [environment variables](https://github.com/Si13n7/Portalizer/wiki/Environment-Variables) are supported.

***

### ElevateFirst

This option determines that only the first process of the launcher is started with administrator privileges.

**Usage:**

* `True` to start the first process  with administrator privileges
* `False` to start the first process with default settings **_(Default)_**

Please note that this option is ignored if the `requestedExecutionLevel` variable in the `app.manifest` file already enforces higher privileges.

***

### ExternAttributes

This option is used to enable external variables.

**Usage:**

* `True` to allow all variables _(**NOT** recommended)_
* `VarName` to allow specified variables; multiple variables are separated by commas

All specified variables can be loaded from an external file located under `%CurDir%\App\_Attributes\VarName`.

***

### FileMap

The files to be redirected to `%CurDir%\Data\Environment`.

It's recommended to use `FileMap` for caches, profiles, and program settings.

It's not recommended to redirect files that are already redirected by [DirMap](#dirmap) or [DirMapApp](#dirmapapp).

**Variables:**

* `FileMap` is used for 32-bit and 64-bit
* `FileMap32` is used for 32-bit
* `FileMap64` is used for 64-bit

**Usage:**
```php
%AppData%\ExampleFile.cfg
%LocalAppData%\ExampleFile.ini
```

Please note that all [environment variables](https://github.com/Si13n7/Portalizer/wiki/Environment-Variables) are supported.

***

### FileMapSimple

Determines how files are redirected.

**Usage:**

* `True` for copying & pasting
* `False` for creating dynamic links **(Default)**

***

### FileSecureMap

Advanced option to redirect files using the command-line Copy function for the highest available compatibility, which is very important for system files.

**Variables:**

* `FileSecureMap` is used for 32-bit and 64-bit
* `FileSecureMap32` is used for 32-bit
* `FileSecureMap64` is used for 64-bit

**Usage:**
```php
%CurDir%\App\_Environment\System\ExampleFile.dll > %WinDir%\System32\ExampleFile.dll
%CurDir%\App\_Environment\SystemX86\ExampleFile.dll > %WinDir%\SysWOW64\ExampleFile.dll
```

Please note that all [environment variables](https://github.com/Si13n7/Portalizer/wiki/Environment-Variables) are supported.

***

### ForceReg

The registry settings to enforce for the portable application.

**Variables:**

* `ForceReg` is used for 32-bit and 64-bit
* `ForceReg32` is used for 32-bit
* `ForceReg64` is used for 64-bit

Please note that the format rules for `ForceReg` are the same as for [DefReg](#defreg).

***

### IgnoredProcesses

Processes that are ignored by the Wait for Exit routines.

**Usage:**

* `ProccessName` to ignore; multiple names are separated by commas

For more information see: [AppWaitFull](#appwaitfull).

***

### RegKeys

The registry keys to be redirected to `%CurDir%\Data\settings.reg`.

**Variables:**

* `RegKeys` is used for 32-bit and 64-bit
* `RegKeys32` is used for 32-bit
* `RegKeys64` is used for 64-bit

**Usage:**
```php
HKCU\Software\ExampleKey
HKLM\SOFTWARE\ExampleKey
```

***

### RmDirs

The directories to be removed when the portable application is closed.

**Variables:**

* `RmDirs` is used for 32-bit and 64-bit
* `RmDirs32` is used for 32-bit
* `RmDirs64` is used for 64-bit

**Usage:**
```php
%AppData%\ExampleDir
%TEMP%\ExampleDir
```

Please note that all [environment variables](https://github.com/Si13n7/Portalizer/wiki/Environment-Variables) are supported.

***

### RmReg

The registry settings to be removed when the portable application is closed.

**Variables:**

* `RmReg` is used for 32-bit and 64-bit
* `RmReg32` is used for 32-bit
* `RmReg64` is used for 64-bit

**Usage:**
```ini
[-HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\MediaResources\icm\ExampleKey]

[HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Drivers32]
"ExampleEntry"=-
```

Please note that the format rules for `RmReg` are the same as for [DefReg](#defreg).

***

### RmRegKeys

The registry keys to be removed when the portable application is closed.

**Variables:**

* `RmRegKeys` is used for 32-bit and 64-bit
* `RmRegKeys32` is used for 32-bit
* `RmRegKeys64` is used for 64-bit

**Usage:**
```php
HKCU\Software\ExampleKey
HKLM\SOFTWARE\ExampleKey
```


***

### SettingsDir

The settings directory name of the portable application.

**Usage:**

```php
%CurDir%\Data
```

It's recommended to use the [internal environment variable](https://github.com/Si13n7/Portalizer/wiki/Environment-Variables#internal-environment-variables) **`%CurDir%`** to define the settings directory name.

***

### UpdaterPath

The full path to the updater executable.

**Variables:**

* `UpdaterPath` is used for 32-bit
* `UpdaterPath64` is used for 64-bit

**Usage:**

```php
%CurDir%\App\NameUpdater.exe
```

It's recommended to use the [internal environment variable](https://github.com/Si13n7/Portalizer/wiki/Environment-Variables#internal-environment-variables-recommended-for-all-path-settings) **`%CurDir%`** to define the updater path.
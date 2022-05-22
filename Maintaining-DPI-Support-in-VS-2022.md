For those that are running Visual Studio on high DPI systems using a setting of 125% (120) DPI or more, opening this project will cause the WinFroms designer to scale different size and location information for the application's UI on subsequent saves. This will break the DPI support for lower DPI systems and cause elements of the application to display incorrectly. Microsoft is aware of the issue, but they haven't yet fixed it since Visual Studio got DPI aware support. As such, there is a well-known workaround where the Visual Studio IDE has to be set to DPI unaware to develop desktop application more consistently.

## Setting Visual Studio 2022 to DPI Unaware
Copy the following script to a file called `Visual Studio 2022 DPI Unaware.reg`, and substitute `Enterprise` with your edition:

```reg
Windows Registry Editor Version 5.00

;Makes VS 2022 DPI unaware so that apps using WinForms will display correctly on low and high DPI machines. 
;The VS 2017 technique of this fix MUST be removed or .NET 6 WinForms will be specifically impacted without
;the possibility to build for lower DPI systems.

[HKEY_CURRENT_USER\Software\Microsoft\Windows NT\CurrentVersion\AppCompatFlags\Layers]
"C:\\Program Files\\Microsoft Visual Studio\\2022\\Enterprise\\Common7\\IDE\\devenv.exe"="DPIUNAWARE"

[HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Image File Execution Options\devenv.exe]
"dpiAwareness"=-
```
After creating the file, run the script, and next time you start Visual Studio, it will be DPI unaware.

## Setting Visual Studio 2022 back to DPI Aware
Copy the following script to a file called `Visual Studio 2022 DPI Aware.reg`, and substitute `Enterprise` with your edition:

```reg
Windows Registry Editor Version 5.00

;Restores the default state of DPI awareness for VS 2022. Just remember that restoring this will make apps 
;using WinForms run with a messed up interface on lower DPI machines.

[HKEY_CURRENT_USER\Software\Microsoft\Windows NT\CurrentVersion\AppCompatFlags\Layers]
"C:\\Program Files\\Microsoft Visual Studio\\2022\\Enterprise\\Common7\\IDE\\devenv.exe"=-
```
After creating the file, run the script, and next time you start Visual Studio, it will be DPI aware.
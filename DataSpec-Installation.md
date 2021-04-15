# Installing DataSpec

## Installing via MSI File

The simplest and easiest way to install Regular is by downloading the relevant .msi file from our [Installers Page](https://github.com/OliverEGreen/Regular/tree/master/Regular/Installers)

**NOTE: You may receive some security warnings, depending on your local or office-wide security settings.**

The installer should look like this: 
<p align="center">
  <img src="https://user-images.githubusercontent.com/29973601/114732626-95b0fb80-9d3a-11eb-9869-99d50e797d0f.jpg" width="526">
</p>

It will install 3 files in your local app data folder:
> C:\ProgramData\Autodesk\Revit\Addins\20XX

&nbsp;
## Installing Using DLL & .addin Files

The second way to install Regular is by manually copying the relevant DLL and .addin files from the repo into the required location.
This is a manual way of doing exactly what the .msi installer carries out automatically.

1. Download the **Regular.dll** and **Regular.Newtonsoft.Json.dll** for the version you want to install from the [bin/64 folder](https://github.com/OliverEGreen/Regular/tree/master/Regular/bin/x64).
2. Download the [Regular.addin](https://github.com/OliverEGreen/Regular/blob/master/Regular.addin) file from the Regular repo.
3. Copy all 3 of the downloaded files to one of the following directories:

* `%appdata%\Autodesk\Revit\Addins\`
* `%appdata%\Autodesk\ApplicationPlugins\`
* `C:\ProgramData\Autodesk\Revit\Addins\` 

## Thanks Advanced Installer

A huge shoutout goes to the team at [Advanced Installer](https://www.advancedinstaller.com) for donating a license to this project! 🙌 
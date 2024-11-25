## First Development Requirement

To be able to debug and have the plugin registered, follow these steps:
 - If the plugin has been installed via the installer, uninstall it
 - Start Visual Studio or any other IDE with Elevated Privileges
 - Register ReactiveUI library as TLB, using a Terminal with Elevated Privileges: _C:\Windows\Microsoft.NET\Framework\v4.0.30319\RegAsm.exe ReactiveUI.dll /tlb_
 - Build the solution
 - In the Registry Editor, add the following key : HKEY_LOCAL_MACHINE\Software\Sparx Systems\EAAddins64\EA-ModelKit with a new _string_ value : EAModelKit.App
 - Register EA-ModelKit dll, using a Terminal with Elevated Privileges: _C:\Windows\Microsoft.NET\Framework\v4.0.30319\RegAsm.exe EA-ModelKit .dll /codebase_

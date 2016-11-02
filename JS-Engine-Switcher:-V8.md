[JavaScriptEngineSwitcher.V8](http://nuget.org/packages/JavaScriptEngineSwitcher.V8) contains adapter `V8JsEngine` (wrapper for the [Microsoft ClearScript.V8](http://clearscript.codeplex.com) version 5.4.7 with support of V8 version 5.3.332.45).

This package does not contain the native ClearScript and V8 assemblies. Therefore, you need to choose and install the most appropriate package(s) for your platform. The following packages are available:

 * [JavaScriptEngineSwitcher.V8.Native.win-x86](http://nuget.org/packages/JavaScriptEngineSwitcher.V8.Native.win-x86)<sup>*</sup>. Contains the native assemblies for Windows (x86).
 * [JavaScriptEngineSwitcher.V8.Native.win-x64](http://nuget.org/packages/JavaScriptEngineSwitcher.V8.Native.win-x64)<sup>*</sup>. Contains the native assemblies for Windows (x64).

<sup>* - Requires `msvcp120.dll` and `msvcr120.dll` assemblies from the [Visual C++ Redistributable Packages for Visual Studio 2013](http://www.microsoft.com/en-us/download/details.aspx?id=40784).<sup>
[JavaScriptEngineSwitcher.ChakraCore](http://nuget.org/packages/JavaScriptEngineSwitcher.ChakraCore) contains adapter `ChakraCoreJsEngine` (wrapper for the [ChakraCore](http://github.com/Microsoft/ChakraCore) of October 29, 2016).
Project was based on the code of [Chakra-Samples](http://github.com/Microsoft/Chakra-Samples) and [jsrt-dotnet](http://github.com/robpaveza/jsrt-dotnet).

This package does not contain the native implementations of ChakraCore. Therefore, you need to choose and install the most appropriate package(s) for your platform. The following packages are available:

 * [JavaScriptEngineSwitcher.ChakraCore.Native.win-x86](http://nuget.org/packages/JavaScriptEngineSwitcher.ChakraCore.Native.win-x86)<sup>*</sup> contains the native assemblies for Windows (x86).
 * [JavaScriptEngineSwitcher.ChakraCore.Native.win-x64](http://nuget.org/packages/JavaScriptEngineSwitcher.ChakraCore.Native.win-x64)<sup>*</sup> contains the native assemblies for Windows (x64).
 * [JavaScriptEngineSwitcher.ChakraCore.Native.win8-arm](http://nuget.org/packages/JavaScriptEngineSwitcher.ChakraCore.Native.win8-arm) contains the native assemblies for Windows (ARM). Only compatible with .NET Core and .NET Framework 4.5.1.
 * [JavaScriptEngineSwitcher.ChakraCore.Native.debian-x64](http://nuget.org/packages/JavaScriptEngineSwitcher.ChakraCore.Native.debian-x64) contains the native assemblies for Debian-based Linux (x64) (Debian, Ubuntu and Linux Mint). Only compatible with .NET Core.
 * [JavaScriptEngineSwitcher.ChakraCore.Native.osx-x64](http://nuget.org/packages/JavaScriptEngineSwitcher.ChakraCore.Native.osx-x64) contains the native assemblies for OS X (x64). Only compatible with .NET Core.

<sup>* - Requires `msvcp140.dll` assembly from the [Visual C++ Redistributable for Visual Studio 2015](http://www.microsoft.com/en-us/download/details.aspx?id=48145).<sup>
[JavaScriptEngineSwitcher.ChakraCore](http://nuget.org/packages/JavaScriptEngineSwitcher.ChakraCore) contains adapter `ChakraCoreJsEngine` (wrapper for the [ChakraCore](http://github.com/Microsoft/ChakraCore) version 1.5.2).
Project was based on the code of [Chakra-Samples](http://github.com/Microsoft/Chakra-Samples) and [jsrt-dotnet](http://github.com/robpaveza/jsrt-dotnet).

This package does not contain the native implementations of ChakraCore. Therefore, you need to choose and install the most appropriate package(s) for your platform. The following packages are available:

 * [JavaScriptEngineSwitcher.ChakraCore.Native.win-x86](http://nuget.org/packages/JavaScriptEngineSwitcher.ChakraCore.Native.win-x86)<sup>1</sup> contains the native assemblies for Windows (x86).
 * [JavaScriptEngineSwitcher.ChakraCore.Native.win-x64](http://nuget.org/packages/JavaScriptEngineSwitcher.ChakraCore.Native.win-x64)<sup>1</sup> contains the native assemblies for Windows (x64).
 * [JavaScriptEngineSwitcher.ChakraCore.Native.win8-arm](http://nuget.org/packages/JavaScriptEngineSwitcher.ChakraCore.Native.win8-arm) contains the native assemblies for Windows (ARM). Only compatible with .NET Core and .NET Framework 4.5.
 * [JavaScriptEngineSwitcher.ChakraCore.Native.debian-x64](http://nuget.org/packages/JavaScriptEngineSwitcher.ChakraCore.Native.debian-x64) contains the native assemblies for Debian-based Linux (x64) (Debian, Ubuntu and Linux Mint). Only compatible with .NET Core.
 * [JavaScriptEngineSwitcher.ChakraCore.Native.osx-x64](http://nuget.org/packages/JavaScriptEngineSwitcher.ChakraCore.Native.osx-x64)<sup>2</sup> contains the native assemblies for OS X (x64). Only compatible with .NET Core.

<sup>1 - Require `msvcp140.dll` assembly from the [Visual C++ Redistributable for Visual Studio 2015](https://www.microsoft.com/en-us/download/details.aspx?id=53840).</sup>

<sup>2 - Require the ICU4C library. To install this library, simply run in your terminal the following command: `brew install icu4c`.</sup>

If you use some other Linux distro, then you can build the ChakraCore assembly by using following [instructions from official repository](https://github.com/Microsoft/ChakraCore/wiki/Building-ChakraCore#linux). Only instead of the latest version of ChakraCore's source code, you need to use a version, that is supported by the JavaScriptEngineSwitcher.ChakraCore.

## Engine settings

You can specify a settings of JS engine during its registration:

```csharp
engineSwitcher.EngineFactories
	.AddChakraCore(new ChakraCoreSettings
	{
		DisableEval = true,
		EnableExperimentalFeatures = true
	})
	;
```

If you manually create an instance of JS engine, then you can pass settings via the constructor:

```csharp
IJsEngine engine = new ChakraCoreJsEngine(
	new ChakraCoreSettings
	{
		DisableEval = true,
		EnableExperimentalFeatures = true
	}
);
```

Consider in detail properties of the <code title="JavaScriptEngineSwitcher.ChakraCore.ChakraCoreSettings">ChakraCoreSettings</code> class:

<table border="1" style="font-size: 0.7em">
	<thead>
		<tr valign="top">
			<th>Property name</th>
			<th>Data&nbsp;type</th>
			<th>Default value</th>
			<th>Description</th>
		</tr>
	</thead>
	<tbody>
		<tr valign="top">
			<td><code>DisableBackgroundWork</code></td>
			<td><code title="System.Boolean">Boolean</code></td>
			<td><code>false</code></td>
			<td>For whether to disable any background work (such as garbage collection).</td>
		</tr>
		<tr valign="top">
			<td><code>DisableNativeCodeGeneration</code></td>
			<td><code title="System.Boolean">Boolean</code></td>
			<td><code>false</code></td>
			<td>Flag for whether to disable native code generation.</td>
		</tr>
		<tr valign="top">
			<td><code>DisableEval</code></td>
			<td><code title="System.Boolean">Boolean</code></td>
			<td><code>false</code></td>
			<td>Flag for whether to disable calls of <code>eval</code> function.</td>
		</tr>
		<tr valign="top">
			<td><code>EnableExperimentalFeatures</code></td>
			<td><code title="System.Boolean">Boolean</code></td>
			<td><code>false</code></td>
			<td>Flag for whether to enable all experimental features.</td>
		</tr>
	</tbody>
</table>
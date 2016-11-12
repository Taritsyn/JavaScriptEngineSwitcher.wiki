[JavaScriptEngineSwitcher.V8](http://nuget.org/packages/JavaScriptEngineSwitcher.V8) contains adapter `V8JsEngine` (wrapper for the [Microsoft ClearScript.V8](http://clearscript.codeplex.com) version 5.4.8 with support of V8 version 5.4.500.40).

This package does not contain the native ClearScript and V8 assemblies. Therefore, you need to choose and install the most appropriate package(s) for your platform. The following packages are available:

 * [JavaScriptEngineSwitcher.V8.Native.win-x86](http://nuget.org/packages/JavaScriptEngineSwitcher.V8.Native.win-x86)<sup>*</sup> contains the native assemblies for Windows (x86).
 * [JavaScriptEngineSwitcher.V8.Native.win-x64](http://nuget.org/packages/JavaScriptEngineSwitcher.V8.Native.win-x64)<sup>*</sup> contains the native assemblies for Windows (x64).

<sup>* - Requires `msvcp120.dll` and `msvcr120.dll` assemblies from the [Visual C++ Redistributable Packages for Visual Studio 2013](http://www.microsoft.com/en-us/download/details.aspx?id=40784).<sup>

## Engine settings

You can specify a settings of JS engine during its registration:

```csharp
engineSwitcher.EngineFactories
	.AddV8(new V8Settings
	{
		MaxNewSpaceSize = 4,
		MaxOldSpaceSize = 8
	})
	;
```

If you manually create an instance of JS engine, then you can pass settings via the constructor:

```csharp
IJsEngine engine = new V8JsEngine(
	new V8Settings
	{
		MaxNewSpaceSize = 4,
		MaxOldSpaceSize = 8
	}
);
```

Consider in detail properties of the <code title="JavaScriptEngineSwitcher.V8.V8Settings">V8Settings</code> class:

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
			<td><code>EnableDebugging</code></td>
			<td><code title="System.Boolean">Boolean</code></td>
			<td><code>false</code></td>
			<td>Flag for whether to enable script debugging features (allows a TCP/IP-based debugging).</td>
		</tr>
		<tr valign="top">
			<td><code>DebugPort</code></td>
			<td><code title="System.UInt16">UInt16</code></td>
			<td><code>9222</code></td>
			<td>TCP/IP port on which to listen for a debugger connection.</td>
		</tr>
		<tr valign="top">
			<td><code>DisableGlobalMembers</code></td>
			<td><code title="System.Boolean">Boolean</code></td>
			<td><code>false</code></td>
			<td>Flag for whether to disable global members.</td>
		</tr>
		<tr valign="top">
			<td><code>MaxNewSpaceSize</code></td>
			<td><code title="System.Int32">Int32</code></td>
			<td><code>0</code></td>
			<td>Maximum size of the new object heap in mebibytes.</td>
		</tr>
		<tr valign="top">
			<td><code>MaxOldSpaceSize</code></td>
			<td><code title="System.Int32">Int32</code></td>
			<td><code>0</code></td>
			<td>Maximum size of the old object heap in mebibytes.</td>
		</tr>
		<tr valign="top">
			<td><code>MaxExecutableSize</code></td>
			<td><code title="System.Int32">Int32</code></td>
			<td><code>0</code></td>
			<td>Maximum size of the executable code heap in mebibytes.</td>
		</tr>
	</tbody>
</table>
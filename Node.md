[JavaScriptEngineSwitcher.Node](http://nuget.org/packages/JavaScriptEngineSwitcher.Node) contains adapter `NodeJsEngine` (wrapper for the [Jering.Javascript.NodeJS](https://github.com/JeringTech/Javascript.NodeJS) version 5.4.0).

This package does not contain the `node.exe`. Therefore, you need to install the [Node.js](https://nodejs.org) and add the `node.exe`'s directory to the `Path` environment variable (automatically done by the official installer).

## Engine settings

You can specify a settings of JS engine during its registration:

```csharp
engineSwitcher.EngineFactories
	.AddNode(new NodeSettings
	{
		TimeoutInterval = TimeSpan.FromMilliseconds(600),
		UseBuiltinLibrary = true
	})
	;
```

If you manually create an instance of JS engine, then you can pass settings via the constructor:

```csharp
IJsEngine engine = new NodeJsEngine(
	new NodeSettings
	{
		TimeoutInterval = TimeSpan.FromMilliseconds(600),
		UseBuiltinLibrary = true
	}
);
```

Consider in detail properties of the <code title="JavaScriptEngineSwitcher.Node.NodeSettings">NodeSettings</code> class:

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
			<td><code>TimeoutInterval</code></td>
			<td><code title="System.TimeSpan">TimeSpan</code></td>
			<td><code>TimeSpan.Zero</code></td>
			<td>
				<p>Interval to wait before the script execution times out.</p>
			</td>
		</tr>
		<tr valign="top">
			<td><code>UseBuiltinLibrary</code></td>
			<td><code title="System.Boolean">Boolean</code></td>
			<td><code>false</code></td>
			<td>
				<p>Flag for whether to use the Node.js built-in library (e.g. <code>require</code> function, <code>process</code> object, etc.).</p>
			</td>
		</tr>
	</tbody>
</table>

## Known issues

Since this module is not based on JS engine, but on runtime, then it does not fully comply with requirements of the JavaScript Engine Switcher:

1. Not supported `undefined` type.
1. There is no full support of `null`.
1. Non-generic versions of the `Evaluate`, `CallFunction` and `GetVariableValue` methods are not supported.
1. `EmbedHostObject` and `EmbedHostType` methods, that responsible for interop, is also not supported.
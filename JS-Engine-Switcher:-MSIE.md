[JavaScriptEngineSwitcher.Msie](http://nuget.org/packages/JavaScriptEngineSwitcher.Msie) contains adapter `MsieJsEngine` (wrapper for the [MSIE JavaScript Engine for .Net](http://github.com/Taritsyn/MsieJavaScriptEngine)).

For correct working of the MSIE JavaScript Engine it is recommended to install Internet Explorer 9+ or Microsoft Edge on the machine.

## Engine settings

You can specify a settings of JS engine during its registration:

```csharp
engineSwitcher.EngineFactories
	.AddMsie(new MsieSettings
	{
		EngineMode = JsEngineMode.ChakraIeJsRt
	})
	;
```

If you manually create an instance of JS engine, then you can pass settings via the constructor:

```csharp
IJsEngine engine = new MsieJsEngine(
	new MsieSettings
	{
		EngineMode = JsEngineMode.ChakraIeJsRt
	}
);
```

Consider in detail properties of the <code title="JavaScriptEngineSwitcher.Msie.MsieSettings">MsieSettings</code> class:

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
			<td>Flag for whether to allow debugging in Visual Studio by adding the <code>debugger</code> statement to script code (only works in the <code>ChakraIeJsRt</code> and <code>ChakraEdgeJsRt</code> modes).</td>
		</tr>
		<tr valign="top">
			<td><code>EngineMode</code></td>
			<td><code title="JavaScriptEngineSwitcher.Msie.JsEngineMode">JsEngineMode</code> enumeration</td>
			<td><code>Auto</code></td>
			<td>JS engine mode. Can take the following values:
			<ul>
				<li><code>Auto</code>. Automatically selects the most modern JS engine from available on the machine.</li>
				<li><code>Classic</code>. Classic MSIE JavaScript engine (supports ECMAScript 3 with possibility of using the ECMAScript 5 Polyfill and the JSON2 library). Requires Internet Explorer 6 or higher on the machine. <strong>Not supported in version for .NET Core.</strong></li>
				<li><code>ChakraActiveScript</code>. ActiveScript version of Chakra JavaScript engine (supports ECMAScript 5). Requires Internet Explorer 9 or higher on the machine. <strong>Not supported in version for .NET Core.</strong></li>
				<li><code>ChakraIeJsRt</code>. “IE” JsRT version of Chakra JavaScript engine (supports ECMAScript 5). Requires Internet Explorer 11 or Microsoft Edge on the machine.</li>
				<li><code>ChakraEdgeJsRt</code>. “Edge” JsRT version of Chakra JavaScript engine (supports ECMAScript 5). Requires Microsoft Edge on the machine.</li>
			</ul>
			</td>
		</tr>
		<tr valign="top">
			<td><code>UseEcmaScript5Polyfill</code></td>
			<td><code title="System.Boolean">Boolean</code></td>
			<td><code>false</code></td>
			<td>Flag for whether to use the ECMAScript 5 Polyfill.</td>
		</tr>
		<tr valign="top">
			<td><code>UseJson2Library</code></td>
			<td><code title="System.Boolean">Boolean</code></td>
			<td><code>false</code></td>
			<td>Flag for whether to use the <a href="http://github.com/douglascrockford/JSON-js">JSON2</a> library</td>
		</tr>
	</tbody>
</table>
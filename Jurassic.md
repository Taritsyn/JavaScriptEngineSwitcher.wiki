[JavaScriptEngineSwitcher.Jurassic](http://nuget.org/packages/JavaScriptEngineSwitcher.Jurassic) contains adapter `JurassicJsEngine` (wrapper for the [Jurassic](http://github.com/paulbartrum/jurassic) version of August 3, 2020).

## Engine settings

You can specify a settings of JS engine during its registration:

```csharp
engineSwitcher.EngineFactories
	.AddJurassic(new JurassicSettings
	{
		StrictMode = true
	})
	;
```

If you manually create an instance of JS engine, then you can pass settings via the constructor:

```csharp
IJsEngine engine = new JurassicJsEngine(
	new JurassicSettings
	{
		StrictMode = true
	}
);
```

Consider in detail properties of the <code title="JavaScriptEngineSwitcher.Jurassic.JurassicSettings">JurassicSettings</code> class:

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
			<td>
				<p>Flag for whether to enable script debugging features (allows a generation of debug information).</p>
				<p>If this is set to <code>true</code> performance and memory usage are negatively impacted.</p>
				<p><p><strong>Not supported in version for .NET Core.</strong></p></p>
			</td>
		</tr>
		<tr valign="top">
			<td><code>EnableIlAnalysis</code></td>
			<td><code title="System.Boolean">Boolean</code></td>
			<td><code>false</code></td>
			<td>Flag for whether to disassemble any generated IL and store it in the associated function.</td>
		</tr>
		<tr valign="top">
			<td><code>EnableHostCollectionsEmbeddingByValue</code></td>
			<td><code title="System.Boolean">Boolean</code></td>
			<td><code>false</code></td>
			<td>
				<p>Flag for whether to enable conversion of host collections, that are passed or returned to script code, to script arrays.</p>
				<p>This property does not allow the embedding of host collections by using a <code title="JavaScriptEngineSwitcher.Core.IJsEngine.EmbedHostObject">EmbedHostObject</code> method, it only affects the internal mechanisms of the Jurassic library.</p>
			</td>
		</tr>
		<tr valign="top">
			<td><code>StrictMode</code></td>
			<td><code title="System.Boolean">Boolean</code></td>
			<td><code>false</code></td>
			<td>Flag for whether to allow run the script in strict mode.</td>
		</tr>
	</tbody>
</table>

## Debugging

Jurassic has limited support of the debugging in Visual Studio 2010-2013.
You can debug only scripts, that have been executed by using the <code title="JavaScriptEngineSwitcher.Core.IJsEngine.ExecuteFile">ExecuteFile</code> method.
In addition, debuggable script must contain a `debugger` statement (see [MSDN](https://msdn.microsoft.com/en-us/library/0bwt76sk%28v=vs.94%29.aspx) for more details).

Here are steps, that you need to do for start of debugging:

 1. Switch the solution in debug mode.
 2. Set the `EnableDebugging` property of the <code title="JavaScriptEngineSwitcher.Jurassic.JurassicSettings">JurassicSettings</code> class to `true`.
 3. Add the `debugger` statements in debuggable scripts.
 4. Click on the **Start** button.
 5. In opened window(s) set breakpoint(s) in the script code.
 6. Click on the **Continue** button.

    ![Jurassic script debugging in Visual Studio 2013](http://i.imgur.com/PCQ9xli.png)

See also [same topic](/paulbartrum/jurassic/wiki/Debugging) in the [Jurassic documentation](/paulbartrum/jurassic/wiki).

## Known issues

Errors when accessing to the constants of embedded types.
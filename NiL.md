[JavaScriptEngineSwitcher.NiL](http://nuget.org/packages/JavaScriptEngineSwitcher.NiL) contains adapter `NiLJsEngine` (wrapper for the [NiL JavaScript Engine](https://github.com/nilproject/NiL.JS) version 2.5.1673).

## Engine settings

You can specify a settings of JS engine during its registration:

```csharp
engineSwitcher.EngineFactories
    .AddNiL(new NiLSettings
    {
        StrictMode = true
    })
    ;
```

If you manually create an instance of JS engine, then you can pass settings via the constructor:

```csharp
IJsEngine engine = new NiLJsEngine(
    new NiLSettings
    {
        StrictMode = true
    }
);
```

Consider in detail properties of the <code title="JavaScriptEngineSwitcher.NiL.NiLSettings">NiLSettings</code> class:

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
            <td><code>DebuggerCallback</code></td>
            <td><code>NiL.JS.Core.DebuggerCallback</code> delegate</td>
            <td><code>null</code></td>
            <td>Debugger callback.</td>
        </tr>
        <tr valign="top">
            <td><code>EnableDebugging</code></td>
            <td><code title="System.Boolean">Boolean</code></td>
            <td><code>false</code></td>
            <td>Flag for whether to enable script debugging features.</td>
        </tr>
        <tr valign="top">
            <td><code>LocalTimeZone</code></td>
            <td><code title="System.TimeZoneInfo">TimeZoneInfo</code></td>
            <td><code>TimeZoneInfo.Local</code></td>
            <td>Local time zone for the <code>Date</code> objects in the script.</td>
        </tr>
        <tr valign="top">
            <td><code>StrictMode</code></td>
            <td><code title="System.Boolean">Boolean</code></td>
            <td><code>false</code></td>
            <td>Flag for whether to allow run the script in strict mode.</td>
        </tr>
    </tbody>
</table>
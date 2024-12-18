[JavaScriptEngineSwitcher.Jurassic](http://nuget.org/packages/JavaScriptEngineSwitcher.Jurassic) contains a `JurassicJsEngine` adapter (wrapper for the [Jurassic](http://github.com/paulbartrum/jurassic) version of November 22, 2024).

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

## Known issues

Errors when accessing to the constants of embedded types.
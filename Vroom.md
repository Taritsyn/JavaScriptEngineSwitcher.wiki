[JavaScriptEngineSwitcher.Vroom](http://nuget.org/packages/JavaScriptEngineSwitcher.Vroom) contains a `VroomJsEngine` adapter (wrapper for the [VroomJs](http://github.com/pauldotknopf/vroomjs-core) version 1.2.3 with support of V8 version 3.17.16.2).

For correct working of the VroomJs on Windows require the [Visual C++ Redistributable for Visual Studio 2012](https://www.microsoft.com/en-us/download/details.aspx?id=30679) and the [Microsoft Visual C++ 2015 Redistributable](https://www.microsoft.com/en-us/download/details.aspx?id=53840).

[VroomJs](http://nuget.org/packages/VroomJs/) package does not contains a native assemblies for Linux and OS X, but you can try to build them by using the following [instruction from official repository](https://github.com/pauldotknopf/vroomjs-core#maclinux).

## Engine settings

You can specify a settings of JS engine during its registration:

```csharp
engineSwitcher.EngineFactories
    .AddVroom(new VroomSettings
    {
        MaxYoungSpaceSize = 4194304,
        MaxOldSpaceSize = 8388608
    })
    ;
```

If you manually create an instance of JS engine, then you can pass settings via the constructor:

```csharp
IJsEngine engine = new VroomJsEngine(
    new VroomSettings
    {
        MaxYoungSpaceSize = 4194304,
        MaxOldSpaceSize = 8388608
    }
);
```

Consider in detail properties of the <code title="JavaScriptEngineSwitcher.Vroom.VroomSettings">VroomSettings</code> class:

<table border="1" style="font-size: 0.7em">
    <thead>
        <tr valign="top">
            <th>Property name</th>
            <th>Data&nbsp;type</th>
            <th>Default value</th>
            <th>Description</th>
        </tr>
    </thead>
        <tr valign="top">
            <td><code>MaxYoungSpaceSize</code></td>
            <td><code title="System.Int32">Int32</code></td>
            <td><code>-1</code></td>
            <td>Maximum size of the young object heap in bytes.</td>
        </tr>
        <tr valign="top">
            <td><code>MaxOldSpaceSize</code></td>
            <td><code title="System.Int32">Int32</code></td>
            <td><code>-1</code></td>
            <td>Maximum size of the old object heap in bytes.</td>
        </tr>
    </tbody>
</table>

## Known issues

Currently, VroomJs has the following issues, that do not allow it to fully comply with requirements of the JavaScript Engine Switcher:

1. Not supported `undefined` type.
2. Errors when calling methods of embedded objects and types, that have several overloaded versions.
3. Errors when accessing to the fields of embedded objects.
4. Inability to embed the instances of delegates.
5. There's no method, that starts the garbage collection.
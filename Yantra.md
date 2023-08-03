[JavaScriptEngineSwitcher.Yantra](http://nuget.org/packages/JavaScriptEngineSwitcher.Yantra) contains adapter `YantraJsEngine` (wrapper for the [Yantra JavaScript Engine](https://yantrajs.com) version 1.2.179).

## Engine settings

You can specify a settings of JS engine during its registration:

```csharp
engineSwitcher.EngineFactories
    .AddYantra(new YantraSettings
    {
        ConsoleCallback = (string type, object[] args) =>
        {
            TextWriter writer = type == "error" ? Console.Error : Console.Out;

            if (type != "log")
            {
                ConsoleColor typeColor;

                switch (type)
                {
                    case "warn":
                        typeColor = ConsoleColor.Yellow;
                        break;
                    case "error":
                        typeColor = ConsoleColor.Red;
                        break;
                    default:
                        typeColor = ConsoleColor.White;
                        break;
                }

                Console.ForegroundColor = typeColor;
                writer.Write("{0}: ", type);
            }

            Console.ForegroundColor = ConsoleColor.White;

            for (int argIndex = 0; argIndex < args.Length; argIndex++)
            {
                if (argIndex > 0)
                {
                    writer.Write(" ");
                }

                writer.Write(args[argIndex] ?? "null");
            }

            writer.WriteLine();
        }
    })
    ;
```

If you manually create an instance of JS engine, then you can pass settings via the constructor:

```csharp
IJsEngine engine = new YantraJsEngine(
    new YantraSettings
    {
        ConsoleCallback = (string type, object[] args) =>
        {
            …
        }
    }
);
```

Consider in detail properties of the <code title="JavaScriptEngineSwitcher.Yantra.YantraSettings">YantraSettings</code> class:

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
            <td><code>ConsoleCallback</code></td>
            <td><code title="JavaScriptEngineSwitcher.Yantra.YantraJsConsoleCallback">YantraJsConsoleCallback</code> delegate</td>
            <td><code>null</code></td>
            <td>JS debugging console callback.</td>
        </tr>
        <tr valign="top">
            <td><code>Debugger</code></td>
            <td><code>YantraJS.Debugger.JSDebugger</code></td>
            <td><code>null</code></td>
            <td>Instance of JS debugger (for example, the <code>YantraJS.Core.Debugger.V8Debugger</code>)</td>
        </tr>
    </tbody>
</table>
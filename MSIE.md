[JavaScriptEngineSwitcher.Msie](http://nuget.org/packages/JavaScriptEngineSwitcher.Msie) contains a `MsieJsEngine` adapter (wrapper for the [MSIE JavaScript Engine for .NET](http://github.com/Taritsyn/MsieJavaScriptEngine)).

For correct working of the MSIE JavaScript Engine it is recommended to install Internet Explorer 9+ or Microsoft Edge Legacy on the machine.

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
            <td><code>AllowReflection</code></td>
            <td><code title="System.Boolean">Boolean</code></td>
            <td><code>false</code></td>
            <td>
                <p>Flag for whether to allow the usage of reflection API in the script code.</p>
                <p>This affects <code>Object.GetType</code>, <code>Exception.GetType</code>, <code>Exception.TargetSite</code> and <code>Delegate.Method</code>.</p>
            </td>
        </tr>
        <tr valign="top">
            <td><code>EnableDebugging</code></td>
            <td><code title="System.Boolean">Boolean</code></td>
            <td><code>false</code></td>
            <td>Flag for whether to allow debugging in Visual Studio by adding the <code>debugger</code> statement to script code.</td>
        </tr>
        <tr valign="top">
            <td><code>EngineMode</code></td>
            <td><code title="JavaScriptEngineSwitcher.Msie.JsEngineMode">JsEngineMode</code> enumeration</td>
            <td><code>Auto</code></td>
            <td>JS engine mode. Can take the following values:
            <ul>
                <li><code>Auto</code>. Automatically selects the most modern JavaScript engine from available on the machine.</li>
                <li><code>Classic</code>. Classic MSIE JavaScript engine (supports ECMAScript 3 with possibility of using the ECMAScript 5 Polyfill and the JSON2 library). Requires Internet Explorer 6 or higher on the machine. <strong>Not supported in version for .NET Core.</strong></li>
                <li><code>ChakraActiveScript</code>. ActiveScript version of Chakra JavaScript engine (supports ECMAScript 5). Requires Internet Explorer 9 or higher on the machine. <strong>Not supported in version for .NET Core.</strong></li>
                <li><code>ChakraIeJsRt</code>. “IE” JsRT version of Chakra JavaScript engine (supports ECMAScript 5). Requires Internet Explorer 11 or Microsoft Edge Legacy on the machine.</li>
                <li><code>ChakraEdgeJsRt</code>. “Edge” JsRT version of Chakra JavaScript engine (supports ECMAScript 5). Requires Microsoft Edge Legacy on the machine.</li>
            </ul>
            </td>
        </tr>
        <tr valign="top">
            <td><code>MaxStackSize</code></td>
            <td><code title="System.Int32">Int32</code></td>
            <td><code>503 808</code> or <code>1 007 616</code></td>
            <td>
                <p>Maximum stack size in bytes.</p>
                <p>Set a <code>0</code> to use the default maximum stack size specified in the header for the executable.</p>
                <p><strong>Not supported in version for .NET Core 1.X.</strong></p>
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

## Debugging

MSIE JavaScript Engine for .NET has support of the debugging in Visual Studio 2010-2012.
In addition, debuggable script must contain a `debugger` statement (see [MSDN](https://msdn.microsoft.com/en-us/library/0bwt76sk%28v=vs.94%29.aspx) for more details).

Here are steps, that you need to do for start of debugging:

 1. Switch the solution in debug mode.
 2. Set the `EnableDebugging` property of the <code title="JavaScriptEngineSwitcher.Msie.MsieSettings">MsieSettings</code> class to `true`.
 3. Add the `debugger` statements in debuggable script code.
 4. Click on the **Start** button.
 5. In opened the **Visual Studio Just-In-Time Debugger** window select the **New instance of Microsoft Visual Studio 2012** item:

    ![“Visual Studio Just-In-Time Debugger” window](http://i.imgur.com/4dxLXAu.png)
 6. In the Visual Studio debugger window open the script block(s) and set breakpoint(s):

    ![Setting of breakpoint in the script blocks](http://i.imgur.com/L77XhLH.png)
 7. Return to the main Visual Studio window and click on the **Continue** button.

    ![MSIE script debugging in Visual Studio 2012](http://i.imgur.com/wNdh4PO.png)
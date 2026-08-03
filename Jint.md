[JavaScriptEngineSwitcher.Jint](http://nuget.org/packages/JavaScriptEngineSwitcher.Jint) contains a `JintJsEngine` adapter (wrapper for the [Jint](http://github.com/sebastienros/jint) version 4.15.3).

## Engine settings

You can specify a settings of JS engine during its registration:

```csharp
engineSwitcher.EngineFactories
    .AddJint(new JintSettings
    {
        StrictMode = true
    })
    ;
```

If you manually create an instance of JS engine, then you can pass settings via the constructor:

```csharp
IJsEngine engine = new JintJsEngine(
    new JintSettings
    {
        StrictMode = true
    }
);
```

Consider in detail properties of the <code title="JavaScriptEngineSwitcher.Jint.JintSettings">JintSettings</code> class:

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
            <td><code>CompileRegex</code></td>
            <td><code title="System.Nullable&lt;System.Boolean&gt;">Nullable&lt;Boolean&gt;</code></td>
            <td><code>false</code></td>
            <td>Value that determines whether to create compiled instances of regular expressions during script pre-compilation:
            <ul>
                <li><code>true</code> - regular expression are compiled by using the <code title="System.Text.RegularExpressions.RegexOptions.Compiled">RegexOptions.Compiled</code> option</li>
                <li><code>false</code> - interpreted .NET regular expression instances are created</li>
                <li><code>null</code> - inherits from the base options of original JS engine</li>
            </ul>
            </td>
        </tr>
        <tr valign="top">
            <td><code>DebuggerBreakCallback</code></td>
            <td><code title="Jint.Runtime.Debugger.DebugHandler.DebugEventHandler">DebugEventHandler</code> delegate</td>
            <td><code>null</code></td>
            <td>Debugger break callback.</td>
        </tr>
        <tr valign="top">
            <td><code>DebuggerExceptionThrownCallback</code></td>
            <td><code title="Jint.Runtime.Debugger.DebugHandler.ExceptionThrownEventHandler">ExceptionThrownEventHandler</code> delegate</td>
            <td><code>null</code></td>
            <td>Debugger exception thrown callback.</td>
        </tr>
        <tr valign="top">
            <td><code>DebuggerStatementHandlingMode</code></td>
            <td><code title="JavaScriptEngineSwitcher.Jint.JsDebuggerStatementHandlingMode">JsDebuggerStatementHandlingMode</code> enumeration</td>
            <td><code>Ignore</code></td>
            <td>Handling mode for script <code>debugger</code> statements. Can take the following values:
            <ul>
                <li><code>Ignore</code>. No action will be taken when encountering a <code>debugger</code> statement.</li>
                <li><code>Clr</code>. <code>debugger</code> statements will trigger debugging through the <code>System.Diagnostics.Debugger</code> class.</li>
                <li><code>Script</code>. <code>debugger</code> statements will trigger a break in Jint's DebugHandler.
                See the <code>DebuggerBreakCallback</code> configuration property.</li>
            </ul>
            </td>
        </tr>
        <tr valign="top">
            <td><code>DebuggerStepCallback</code></td>
            <td><code title="Jint.Runtime.Debugger.DebugHandler.DebugEventHandler">DebugEventHandler</code></td>
            <td><code>null</code></td>
            <td>Debugger step callback.</td>
        </tr>
        <tr valign="top">
            <td><code>DisableEval</code></td>
            <td><code title="System.Boolean">Boolean</code></td>
            <td><code>false</code></td>
            <td>Flag for whether to disable calls of <code>eval</code> function with custom code and <code>Function</code> constructors taking function code as string.</td>
        </tr>
        <tr valign="top">
            <td><code>EnableDebugging</code></td>
            <td><code title="System.Boolean">Boolean</code></td>
            <td><code>false</code></td>
            <td>Flag for whether to enable debug mode.</td>
        </tr>
        <tr valign="top">
            <td><code>LocalTimeZone</code></td>
            <td><code title="System.TimeZoneInfo">TimeZoneInfo</code></td>
            <td><code>TimeZoneInfo.Local</code></td>
            <td>Local time zone for the <code>Date</code> objects in the script.</td>
        </tr>
        <tr valign="top">
            <td><code>MaxArraySize</code></td>
            <td><code title="System.UInt32">UInt32</code></td>
            <td><code>UInt32.MaxValue</code></td>
            <td>Maximum size for JavaScript array.</td>
        </tr>
        <tr valign="top">
            <td><code>MaxJsonParseDepth</code></td>
            <td><code title="System.Int32">Int32</code></td>
            <td><code>64</code></td>
            <td>Maximum depth allowed when parsing JSON data using the <code>JSON.parse</code> static method.</td>
        </tr>
        <tr valign="top">
            <td><code>MaxRecursionDepth</code></td>
            <td><code title="System.Int32">Int32</code></td>
            <td><code>-1</code></td>
            <td>Maximum allowed depth of recursion:
            <ul>
                <li><code>-1</code> - recursion without limits;</li>
                <li><code>N</code> - one scope function can be called no more than N times.</li>
            </ul>
            </td>
        </tr>
        <tr valign="top">
            <td><code>MaxStatements</code></td>
            <td><code title="System.Int32">Int32</code></td>
            <td><code>0</code></td>
            <td>Maximum number of statements.</td>
        </tr>
        <tr valign="top">
            <td><code>MemoryLimit</code></td>
            <td><code title="System.Int64">Int64</code></td>
            <td><code>0</code></td>
            <td>Current memory limit for a engine in bytes.</td>
        </tr>
        <tr valign="top">
            <td><code>RegexTimeoutInterval</code></td>
            <td><code title="System.Nullable&lt;System.TimeSpan&gt;">Nullable&lt;TimeSpan&gt;</code></td>
            <td><code>null</code></td>
            <td>
                <p>Timeout interval for regular expressions.</p>
                <p>If the value of this property is null, then the value of regular expression timeout interval are taken from the <code>TimeoutInterval</code> property.</p>
            </td>
        </tr>
        <tr valign="top">
            <td><code>RetainFunctionSourceText</code></td>
            <td><code title="System.Boolean">Boolean</code></td>
            <td><code>true</code></td>
            <td>
                <p>Flag for whether to retain the full source text of parsed functions.</p>
                <p>When this property is set to <code>true</code>, <code>Function.prototype.toString()</code> returns the original source;
                otherwise, <code>toString()</code> returns a <code>function name() { [native code] }</code> placeholder and the script source is not kept in memory.</p>
            </td>
        </tr>
        <tr valign="top">
            <td><code>StrictMode</code></td>
            <td><code title="System.Boolean">Boolean</code></td>
            <td><code>false</code></td>
            <td>Flag for whether to allow run the script in strict mode.</td>
        </tr>
        <tr valign="top">
            <td><code>TimeoutInterval</code></td>
            <td><code title="System.TimeSpan">TimeSpan</code></td>
            <td><code>TimeSpan.Zero</code></td>
            <td>Interval to wait before the script execution times out.</td>
        </tr>
    </tbody>
</table>
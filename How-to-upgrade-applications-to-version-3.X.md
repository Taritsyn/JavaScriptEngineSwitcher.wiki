## Breaking changes

### Core

Now you can implement your own version of the <code title="JavaScriptEngineSwitcher.Core.JsEngineSwitcher">JsEngineSwitcher</code> class. To do this, you must create a class, that implements the <code title="JavaScriptEngineSwitcher.Core.IJsEngineSwitcher">IJsEngineSwitcher</code> interface and assign an instance of this class to the `Current` property (this property should be used instead of the `Instance` property) of <code title="JavaScriptEngineSwitcher.Core.JsEngineSwitcher">JsEngineSwitcher</code> class:

```csharp
JsEngineSwitcher.Current = new MyJsEngineSwitcher();
```

Because of appearance of this feature, you need to make changes in the source code of your applications: change the type of variables, parameters or properties from <code title="JavaScriptEngineSwitcher.Core.JsEngineSwitcher">JsEngineSwitcher</code> to <code title="JavaScriptEngineSwitcher.Core.IJsEngineSwitcher">IJsEngineSwitcher</code>.


In <code title="JavaScriptEngineSwitcher.Core.IJsEngine">IJsEngine</code> interface was added `SupportsScriptInterruption` property and `Interrupt` method. Since not all JS engines support ability to interrupt execution of the script, then before calling of `Interrupt` method should always check the value of `SupportsScriptInterruption` property:

```csharp
if (engine.SupportsScriptInterruption)
{
	engine.Interrupt();
}
```

After calling of the `Interrupt` method, execution of scripts ends with an error, therefore you should catch the <code title="JavaScriptEngineSwitcher.Core.JsScriptInterruptedException">JsScriptInterruptedException</code> exception (or catch a more common exception - <code title="JavaScriptEngineSwitcher.Core.JsException">JsException</code>).

### V8

Microsoft ClearScript.V8 and JavaScriptEngineSwitcher.V8 now requires .NET Framework 4.5 or greater.

`MaxExecutableSize` configuration property became obsolete.

### ChakraCore

[JavaScriptEngineSwitcher.ChakraCore.Native.debian-x64](http://nuget.org/packages/JavaScriptEngineSwitcher.ChakraCore.Native.debian-x64) package has been replaced by the [JavaScriptEngineSwitcher.ChakraCore.Native.linux-x64](http://nuget.org/packages/JavaScriptEngineSwitcher.ChakraCore.Native.linux-x64) package.

ICU-57 library was embedded into the `libChakraCore.so` and `libChakraCore.dylib` assemblies (because of this, assemblies sizes is increased by 2,5 times).
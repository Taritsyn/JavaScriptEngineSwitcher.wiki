## Breaking changes

### Core

#### IJsEngineSwitcher interface

Now you can implement your own version of the <code title="JavaScriptEngineSwitcher.Core.JsEngineSwitcher">JsEngineSwitcher</code> class. To do this, you must create a class, that implements the <code title="JavaScriptEngineSwitcher.Core.IJsEngineSwitcher">IJsEngineSwitcher</code> interface and assign an instance of this class to the `Current` property (this property should be used instead of the `Instance` property) of <code title="JavaScriptEngineSwitcher.Core.JsEngineSwitcher">JsEngineSwitcher</code> class:

```csharp
JsEngineSwitcher.Current = new MyJsEngineSwitcher();
```

Because of appearance of this feature, you need to make changes in the source code of your applications: change the type of variables, parameters or properties from <code title="JavaScriptEngineSwitcher.Core.JsEngineSwitcher">JsEngineSwitcher</code> to <code title="JavaScriptEngineSwitcher.Core.IJsEngineSwitcher">IJsEngineSwitcher</code>.

#### Reorganization of exceptions

During reorganization of exceptions, the following changes were made:

 1. Format of the error messages was unified.
 1. Created a new exception classes: <code title="JavaScriptEngineSwitcher.Core.JsCompilationException">JsCompilationException</code>, <code title="JavaScriptEngineSwitcher.Core.JsEngineException">JsEngineException</code>, <code title="JavaScriptEngineSwitcher.Core.JsFatalException">JsFatalException</code>, <code title="JavaScriptEngineSwitcher.Core.JsInterruptedException">JsInterruptedException</code>, <code title="JavaScriptEngineSwitcher.Core.JsTimeoutException">JsTimeoutException</code> and <code title="JavaScriptEngineSwitcher.Core.JsUsageException">JsUsageException</code>. These exceptions are responsible for handling errors, some of which were previously handled by the <code title="JavaScriptEngineSwitcher.Core.JsRuntimeException">JsRuntimeException</code> class.
 1. In the <code title="JavaScriptEngineSwitcher.Core.JsException">JsException</code> class was added two new properties: `Category` and `Description`.
 1. From the <code title="JavaScriptEngineSwitcher.Core.JsRuntimeException">JsRuntimeException</code> class was removed one property - `ErrorCode`.
 1. In the <code title="JavaScriptEngineSwitcher.Core.JsRuntimeException">JsRuntimeException</code> class was added three new properties: `Type`, `DocumentName` and `CallStack`.
 1. <code title="JavaScriptEngineSwitcher.Core.JsEngineLoadException">JsEngineLoadException</code> class now is inherited from the <code title="JavaScriptEngineSwitcher.Core.JsEngineException">JsEngineException</code> class.
 1. Removed a <code title="JavaScriptEngineSwitcher.Core.EmptyValueException">EmptyValueException</code> class.
 1. `Format` method of the <code title="JavaScriptEngineSwitcher.Core.Helpers.JsErrorHelpers">JsErrorHelpers</code> class was renamed to the `GenerateErrorDetails`.

Now exception hierarchy looks like this:

  * <code title="JavaScriptEngineSwitcher.Core.JsException">JsException</code>
    * <code title="JavaScriptEngineSwitcher.Core.JsEngineException">JsEngineException</code>
      * <code title="JavaScriptEngineSwitcher.Core.JsEngineLoadException">JsEngineLoadException</code>
    * <code title="JavaScriptEngineSwitcher.Core.JsFatalException">JsFatalException</code>
    * <code title="JavaScriptEngineSwitcher.Core.JsScriptException">JsScriptException</code>
      * <code title="JavaScriptEngineSwitcher.Core.JsCompilationException">JsCompilationException</code>
      * <code title="JavaScriptEngineSwitcher.Core.JsRuntimeException">JsRuntimeException</code>
         * <code title="JavaScriptEngineSwitcher.Core.JsInterruptedException">JsInterruptedException</code>
         * <code title="JavaScriptEngineSwitcher.Core.JsTimeoutException">JsTimeoutException</code>
    * <code title="JavaScriptEngineSwitcher.Core.JsUsageException">JsUsageException</code>
  * <code title="JavaScriptEngineSwitcher.Core.JsEngineNotFoundException">JsEngineNotFoundException</code>

#### Script interruption

In <code title="JavaScriptEngineSwitcher.Core.IJsEngine">IJsEngine</code> interface was added `SupportsScriptInterruption` property and `Interrupt` method. Since not all JS engines support ability to interrupt execution of the script, then before calling of `Interrupt` method should always check the value of `SupportsScriptInterruption` property:

```csharp
if (engine.SupportsScriptInterruption)
{
	engine.Interrupt();
}
```

After calling of the `Interrupt` method, execution of scripts ends with an error, therefore you should catch the <code title="JavaScriptEngineSwitcher.Core.JsInterruptedException">JsInterruptedException</code> exception.

### V8

Microsoft ClearScript.V8 and JavaScriptEngineSwitcher.V8 now requires .NET Framework 4.5+ and the [Microsoft Visual C++ Redistributable for Visual Studio 2017](https://www.visualstudio.com/downloads/#microsoft-visual-c-redistributable-for-visual-studio-2017).

`MaxExecutableSize` configuration property became obsolete.

### Jint

`Timeout` configuration property has been replaced by the `TimeoutInterval` property (default `TimeSpan.Zero`).

### ChakraCore

Now the ChakraCore for Windows requires the [Microsoft Visual C++ Redistributable for Visual Studio 2017](https://www.visualstudio.com/downloads/#microsoft-visual-c-redistributable-for-visual-studio-2017).
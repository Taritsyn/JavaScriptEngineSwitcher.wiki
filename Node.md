[JavaScriptEngineSwitcher.Node](http://nuget.org/packages/JavaScriptEngineSwitcher.Node) contains adapter `NodeJsEngine` (wrapper for the [Jering.Javascript.NodeJS](https://github.com/JeringTech/Javascript.NodeJS) version 7.0.0 Beta 5).

This package does not contain the `node.exe`. Therefore, you need to install the [Node.js](https://nodejs.org) and add the `node.exe`'s directory to the `Path` environment variable (automatically done by the official installer).

## Engine settings

You can specify a settings of JS engine during its registration:

```csharp
engineSwitcher.EngineFactories
    .AddNode(new NodeSettings
    {
        TimeoutInterval = TimeSpan.FromMilliseconds(600),
        UseBuiltinLibrary = true
    })
    ;
```

If you manually create an instance of JS engine, then you can pass settings via the constructor:

```csharp
IJsEngine engine = new NodeJsEngine(
    new NodeSettings
    {
        TimeoutInterval = TimeSpan.FromMilliseconds(600),
        UseBuiltinLibrary = true
    }
);
```

Consider in detail properties of the <code title="JavaScriptEngineSwitcher.Node.NodeSettings">NodeSettings</code> class:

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
            <td><code>TimeoutInterval</code></td>
            <td><code title="System.TimeSpan">TimeSpan</code></td>
            <td><code>TimeSpan.Zero</code></td>
            <td>
                <p>Interval to wait before the script execution times out.</p>
            </td>
        </tr>
        <tr valign="top">
            <td><code>UseBuiltinLibrary</code></td>
            <td><code title="System.Boolean">Boolean</code></td>
            <td><code>false</code></td>
            <td>
                <p>Flag for whether to use the Node.js built-in library (e.g. <code>require</code> function, <code>process</code> object, etc.).</p>
            </td>
        </tr>
    </tbody>
</table>

## Runtime settings

In the Jering.Javascript.NodeJS library, the Node.js runtime is represented as a service that implements the <code title="Jering.Javascript.NodeJS.INodeJSService">INodeJSService</code> interface.
The default implementation of <code title="Jering.Javascript.NodeJS.INodeJSService">INodeJSService</code> is <code title="Jering.Javascript.NodeJS.HttpNodeJSService">HttpNodeJSService</code>, that can be configured by using the following options:

  1. [NodeJSProcessOptions](https://github.com/JeringTech/Javascript.NodeJS#nodejsprocessoptions)
  1. [OutOfProcessNodeJSServiceOptions](https://github.com/JeringTech/Javascript.NodeJS#outofprocessnodejsserviceoptions)

Since the Node JS service is a singleton, we cannot create its instance inside the <code title="JavaScriptEngineSwitcher.Node.NodeJsEngine">NodeJsEngine</code> class, but we can pass its instance through the constructor:

```charp
IJsEngine engine = new NodeJsEngine(new MyNodeJSService());
```

In the case, if using a version of constructor that does not accept the Node JS service as a parameter, then used the default implementation of service - instance of the <code title="JavaScriptEngineSwitcher.Node.DefaultNodeJsService">DefaultNodeJsService</code> class.
<code title="JavaScriptEngineSwitcher.Node.DefaultNodeJsService">DefaultNodeJsService</code> class is a wrapper around the <a href="https://github.com/JeringTech/Javascript.NodeJS#static-api"><code title="Jering.Javascript.NodeJS.StaticNodeJSService">StaticNodeJSService</code></a> class.
Therefore, we can use the `Configure` method of <code title="Jering.Javascript.NodeJS.StaticNodeJSService">StaticNodeJSService</code> class to configure the default Node JS service:

```csharp
…
using Jering.Javascript.NodeJS;
…
using JavaScriptEngineSwitcher.Core;
using JavaScriptEngineSwitcher.Node;
…

namespace JavaScriptEngineSwitcher.Sample.ConsoleApp
{
    class Program
    {
        static void Main(string[] args)
        {
            StaticNodeJSService.Configure<OutOfProcessNodeJSServiceOptions>(
                options => options.ConnectionTimeoutMS = 300);

            using (IJsEngine engine = new NodeJsEngine())
            {
                …
            }
        }
    }
}
```

It is worth noting that configuration must be performed before the first instance of <code title="JavaScriptEngineSwitcher.Node.NodeJsEngine">NodeJsEngine</code> class is created.

Next, consider examples of the Node JS service configuration in ASP.NET applications.

### ASP.NET 4.X

Before reading this subsection, you need to read the information from the [“Registration of JS engines > ASP.NET 4.X”](/Taritsyn/JavaScriptEngineSwitcher/wiki/Registration-of-JS-engines#aspnet-4x) subsection.

In ASP.NET MVC, Web Forms and Web Pages configuring of the default Node JS service should be done by using the `Configure` method of <code title="Jering.Javascript.NodeJS.StaticNodeJSService">StaticNodeJSService</code> class:

```csharp
StaticNodeJSService.Configure<OutOfProcessNodeJSServiceOptions>(
    options => options.ConnectionTimeoutMS = 300);

IJsEngineSwitcher engineSwitcher = JsEngineSwitcher.Current;
engineSwitcher.EngineFactories.AddNode();
engineSwitcher.DefaultEngineName = NodeJsEngine.EngineName;
```

To use your own implementation of the Node JS service you need to pass its instance to one version of the `AddNode` method:

```csharp
JsEngineSwitcher.Current.EngineFactories.AddNode(new MyNodeJSService());
```

### ASP.NET Core

Before reading this subsection, you need to read the information from the [“Registration of JS engines > ASP.NET Core”](/Taritsyn/JavaScriptEngineSwitcher/wiki/Registration-of-JS-engines#aspnet-core) subsection.

In ASP.NET Core applications configuring of the default Node JS service should be done by using the dependency injection based API:

```csharp
services.AddNodeJS();
services.Configure<OutOfProcessNodeJSServiceOptions>(
    options => options.ConnectionTimeoutMS = 300);

services.AddJsEngineSwitcher(options =>
    options.DefaultEngineName = NodeJsEngine.EngineName
)
    .AddNode(services)
    ;
```

The main feature of this example is that a collection of services is passed to the `AddNode` method.
This is necessary to create an instance of the service with all specified settings.

## Known issues

Since this module is not based on JS engine, but on runtime, then it does not fully comply with requirements of the JavaScript Engine Switcher:

1. Not supported `undefined` type.
1. There is no full support of `null`.
1. Non-generic versions of the `Evaluate`, `CallFunction` and `GetVariableValue` methods are not supported.
1. `EmbedHostObject` and `EmbedHostType` methods, that responsible for interop, is also not supported.
1. In the [multi-process mode of Jering.Javascript.NodeJS](https://github.com/JeringTech/Javascript.NodeJS#enabling-multi-process-concurrency) library can not to store a state of JS engine.
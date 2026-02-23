[JavaScriptEngineSwitcher.ChakraCore](http://nuget.org/packages/JavaScriptEngineSwitcher.ChakraCore) contains a `ChakraCoreJsEngine` adapter (wrapper for the [ChakraCore](https://github.com/chakra-core/ChakraCore) version of February 19, 2026.
Project was based on the code of [Chakra-Samples](http://github.com/Microsoft/Chakra-Samples) and [jsrt-dotnet](http://github.com/robpaveza/jsrt-dotnet).

This package does not contain the native implementations of ChakraCore. Therefore, you need to choose and install the most appropriate package(s) for your platform. The following packages are available:

 * [JavaScriptEngineSwitcher.ChakraCore.Native.win-x86](http://nuget.org/packages/JavaScriptEngineSwitcher.ChakraCore.Native.win-x86) contains the native assembly for Windows (x86).
 * [JavaScriptEngineSwitcher.ChakraCore.Native.win-x64](http://nuget.org/packages/JavaScriptEngineSwitcher.ChakraCore.Native.win-x64) contains the native assembly for Windows (x64).
 * [JavaScriptEngineSwitcher.ChakraCore.Native.win-arm](http://nuget.org/packages/JavaScriptEngineSwitcher.ChakraCore.Native.win-arm) contains the native assembly for Windows (ARM). Only compatible with .NET Core and .NET Framework 4.5.
 * [JavaScriptEngineSwitcher.ChakraCore.Native.win-arm64](http://nuget.org/packages/JavaScriptEngineSwitcher.ChakraCore.Native.win-arm64) contains the native assembly for Windows (ARM64). Only compatible with .NET Core and .NET Framework 4.5.
 * [JavaScriptEngineSwitcher.ChakraCore.Native.linux-x64](http://nuget.org/packages/JavaScriptEngineSwitcher.ChakraCore.Native.linux-x64) contains the native assembly for Linux (x64). Only compatible with .NET Core.
 * [JavaScriptEngineSwitcher.ChakraCore.Native.osx-x64](http://nuget.org/packages/JavaScriptEngineSwitcher.ChakraCore.Native.osx-x64) contains the native assembly for OS X (x64). Only compatible with .NET Core.

If you need support for other operating systems, then you can build the ChakraCore assembly by using following [instructions from official repository](https://github.com/chakra-core/ChakraCore/wiki/Building-ChakraCore). Only instead of the latest version of ChakraCore's source code, you need to use a version, that is supported by the JavaScriptEngineSwitcher.ChakraCore.

### Mono support

JavaScriptEngineSwitcher.ChakraCore.Native.linux-x64 and JavaScriptEngineSwitcher.ChakraCore.Native.osx-x64 packages do not support installation under [Mono](http://www.mono-project.com/), but you can to install the native assemblies manually.

#### Linux

First you need to get the `libChakraCore.so` assembly file. You have 3 ways to do this:

 1. Download a assembly file from [official repository](https://github.com/chakra-core/ChakraCore/releases).
 1. Download a assembly file from the [JavaScript Engine Switcher's project repository](https://github.com/Taritsyn/JavaScriptEngineSwitcher/tree/master/lib/ChakraCore/runtimes/linux-x64/native).
 1. Extract a assembly file from the [JavaScriptEngineSwitcher.ChakraCore.Native.linux-x64](http://nuget.org/packages/JavaScriptEngineSwitcher.ChakraCore.Native.linux-x64/) package. The `libChakraCore.so` file is located in the `runtimes/linux-x64/native/` directory of NuGet package.
 1. [Build a assembly file](https://github.com/chakra-core/ChakraCore/wiki/Building-ChakraCore#linux) from the source code.

Afterwards open a terminal window and change directory to the directory where the `libChakraCore.so` file is located. Next, enter the following command:

```
sudo cp libChakraCore.so /usr/local/lib/
sudo ldconfig
```

#### OS X

First you need to get the `libChakraCore.dylib` assembly file. You have 3 ways to do this:

 1. Download a assembly file from [official repository](https://github.com/chakra-core/ChakraCore/releases).
 1. Download a assembly file from the [JavaScript Engine Switcher's project repository](https://github.com/Taritsyn/JavaScriptEngineSwitcher/tree/master/lib/ChakraCore/runtimes/osx-x64/native).
 1. Extract a assembly file from the [JavaScriptEngineSwitcher.ChakraCore.Native.osx-x64](http://nuget.org/packages/JavaScriptEngineSwitcher.ChakraCore.Native.osx-x64/) package. The `libChakraCore.dylib` file is located in the `runtimes/osx-x64/native/` directory of NuGet package.
 1. [Build a assembly file](https://github.com/chakra-core/ChakraCore/wiki/Building-ChakraCore#os-x) from the source code.

Afterwards open a terminal window and change directory to the directory where the `libChakraCore.dylib` file is located. Next, enter the following command:

```
mkdir -p /usr/local/lib/ && cp libChakraCore.dylib "$_"
```

## Engine settings

You can specify a settings of JS engine during its registration:

```csharp
engineSwitcher.EngineFactories
    .AddChakraCore(new ChakraCoreSettings
    {
        DisableEval = true,
        EnableExperimentalFeatures = true
    })
    ;
```

If you manually create an instance of JS engine, then you can pass settings via the constructor:

```csharp
IJsEngine engine = new ChakraCoreJsEngine(
    new ChakraCoreSettings
    {
        DisableEval = true,
        EnableExperimentalFeatures = true
    }
);
```

Consider in detail properties of the <code title="JavaScriptEngineSwitcher.ChakraCore.ChakraCoreSettings">ChakraCoreSettings</code> class:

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
            <td><code>DisableBackgroundWork</code></td>
            <td><code title="System.Boolean">Boolean</code></td>
            <td><code>false</code></td>
            <td>Flag for whether to disable any background work (such as garbage collection).</td>
        </tr>
        <tr valign="top">
            <td><code>DisableEval</code></td>
            <td><code title="System.Boolean">Boolean</code></td>
            <td><code>false</code></td>
            <td>Flag for whether to disable calls of <code>eval</code> function with custom code and <code>Function</code> constructors taking function code as string.</td>
        </tr>
        <tr valign="top">
            <td><code>DisableExecutablePage&shy;Allocation</code></td>
            <td><code title="System.Boolean">Boolean</code></td>
            <td><code>false</code></td>
            <td>
                <p>Flag for whether to disable executable page allocation.</p>
                <p>This also implies that Native Code generation will be turned off.</p>
                <p>Note that this will break JavaScript stack decoding in tools like WPA since they rely on allocation of unique thunks to interpret each function and allocation of those thunks will be disabled as well.</p>
            </td>
        </tr>
        <tr valign="top">
            <td><code>DisableFatalOnOOM</code></td>
            <td><code title="System.Boolean">Boolean</code></td>
            <td><code>true</code></td>
            <td>Flag for whether to disable Failfast fatal error on OOM.</td>
        </tr>
        <tr valign="top">
            <td><code>DisableNativeCodeGeneration</code></td>
            <td><code title="System.Boolean">Boolean</code></td>
            <td><code>false</code></td>
            <td>Flag for whether to disable native code generation.</td>
        </tr>
        <tr valign="top">
            <td><code>EnableExperimentalFeatures</code></td>
            <td><code title="System.Boolean">Boolean</code></td>
            <td><code>false</code></td>
            <td>Flag for whether to enable all experimental features.</td>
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
            <td><code>MemoryLimit</code></td>
            <td><code title="System.UIntPtr">UIntPtr</code></td>
            <td><code>new UIntPtr(uint.MaxValue)</code> or <code>new UIntPtr(ulong.MaxValue)</code></td>
            <td>Current memory limit for a runtime in bytes. By default, no limit.</td>
        </tr>
    </tbody>
</table>
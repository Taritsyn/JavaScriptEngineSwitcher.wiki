[JavaScriptEngineSwitcher.Vroom](http://nuget.org/packages/JavaScriptEngineSwitcher.Vroom) contains adapter `VroomJsEngine` (wrapper for the [VroomJs](http://github.com/pauldotknopf/vroomjs-core) version 1.2.3 with support of V8 version 3.17.16.2).

For correct working of the VroomJs on Windows require assemblies `msvcr110.dll` from the Visual C++ Redistributable for Visual Studio 2012 and `msvcp140.dll` from the Microsoft Visual C++ 2015 Redistributable.

## Post-install actions

If in your system does not assemblies `msvcr110.dll` and `msvcp140.dll`, then download and install the Visual C++ Redistributable Packages for Visual Studio [2012](http://www.microsoft.com/en-us/download/details.aspx?id=30679) and [2015](http://www.microsoft.com/en-us/download/details.aspx?id=53840).

## Known issues

Currently, VroomJs has the following issues, that do not allow it to fully comply with requirements of the JavaScript Engine Switcher:

1. Not supported `undefined` type.
2. Errors when calling methods of embedded objects and types, that have several overloaded versions.
3. Errors when accessing to the fields of embedded objects.
4. Inability to embed the instances of delegates.
5. There's no method, that starts the garbage collection.
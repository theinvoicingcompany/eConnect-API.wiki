# Symbols
Source is publicly available on symbolsource.org. Use this service to debug the NuGET package without having the code locally. 

## Symbol/source server URL

http://nuget.gw.symbolsource.org/Public/NuGet

## Configuring Visual Studio

To configure Visual Studio for symbol/server use, follow these instructions:

Go to Tools -> Options -> Debugger -> General.

Uncheck “Enable Just My Code (Managed only)”.

Uncheck “Enable .NET Framework source stepping”. Yes, it is misleading, but if you don't, then Visual Studio will ignore your custom server order (see further on) and only use it's own servers.

Check “Enable source server support”.

Uncheck “Require source files to exactly match the original version”

Go to Tools -> Options -> Debugger -> Symbols.

Select a folder for the local symbol/source cache. You may experience silent failures in getting symbols if it doesn't exist or is read-only for some reason.
Add symbol servers under “Symbol file (.pdb) locations”. Pay attention to the correct order, because some servers may contain symbols for the same binaries: with or without sources. We recommend the following setup:

* http://referencesource.microsoft.com/symbols
* http://nuget.gw.symbolsource.org/Public/NuGet
* (other symbol servers with sources)
* http://msdl.microsoft.com/download/symbols
* (other symbol servers without sources)
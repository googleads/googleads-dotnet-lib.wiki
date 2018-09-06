Starting in v23.0.0 this library has support for .NET Standard 2.0. There are some current limitations when using this library on .NET Core 2.0.

## Logging cannot be configured through App.config or Web.config
Logging configuration isn't supported through `App.config` or `Web.config`. You can do this at runtime instead, as follows:

```csharp
TraceUtilities.Configure(TraceUtilities.DETAILED_REQUEST_LOGS_SOURCE,
    "C:\\Logs\\simply_detailed_logs.log", SourceLevels.All);

TraceUtilities.Configure(TraceUtilities.SUMMARY_REQUEST_LOGS_SOURCE,
    "C:\\Logs\\simply_summary_logs.log", SourceLevels.All);
```

## No support for proxies
This library uses WCF which has [limited proxy support](https://github.com/dotnet/wcf/issues/1592) in .NET Core 2.0. 
Support is planned for .NET Core 2.1.
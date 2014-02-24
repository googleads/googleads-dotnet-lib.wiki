#Introduction
When debugging AdWords API calls, one important resource is the SOAP messages you send to the server. The following wiki shows how to obtain SOAP logs.

#Option 1: Use SOAP logs
The AdWords API client library logs SOAP requests. You can control the settings through your `App.config / Web.config` using the following keys:

```
  <add key="LogPath" value="C:\Logs\"/>
  <add key="LogToConsole" value="false"/>
  <add key="LogToFile" value="true"/>
  <add key="MaskCredentials" value="false"/>
  <add key="LogErrorsOnly" value="false"/>
```
#Option 2: Use Fiddler
You can use Fiddler, an HTTP(S) proxy to capture traffic from the AdWords API client library. Fiddler is available for download from http://www.fiddler2.com/fiddler2/.

Once you download and start Fiddler, set your client library's proxy url using the following keys in `App.config / Web.config`.

```
  <add key="ProxyServer" value=""/>
  <add key="ProxyUser" value=""/>
  <add key="ProxyPassword" value=""/>
  <add key="ProxyDomain" value=""/>
```

By default, Fiddler acts as a proxy on localhost:8888, so you can set your `ProxyServer` key to http://localhost:8888. You also need to turn on HTTPS decryption. Various fiddler options are explained on http://www.fiddler2.com/Fiddler/help/OptionsUI.asp.

#Option 3: Use System.Net tracing
Options 1 and 2 are good for most situations, but if you absolutely need the raw logs for the HTTP(S) calls you make, then you can use System.Net tracing options. You need to add the following lines to your `App.config` to achieve this:

```
<system.diagnostics>
  <trace autoflush="true" />
  <sources>
    <source name="System.Net">
      <listeners>
        <add name="System.Net"/>
      </listeners>
    </source>
    <source name="System.Net.Sockets">
      <listeners>
        <add name="System.Net"/>
      </listeners>
    </source>
    <source name="System.Net.Cache">
      <listeners>
        <add name="System.Net"/>
      </listeners>
    </source>
  </sources>
  <sharedListeners>
    <add
      name="System.Net"
      type="System.Diagnostics.TextWriterTraceListener"
      initializeData="System.Net.trace.log"/>
  </sharedListeners>
  <switches>
    <add name="System.Net" value="Verbose" />
    <add name="System.Net.Sockets" value="Verbose" />
    <add name="System.Net.Cache" value="Verbose" />
  </switches>
</system.diagnostics>
```
When you run your application, the detailed trace will be written to `System.Net.trace.log`.
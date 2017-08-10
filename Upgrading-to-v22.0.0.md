# Upgrading your client library to v22.0.0

In v22.0.0, the Ads API .NET library upgraded its SOAP backend from System.Web.Services to System.ServiceModel (WCF). System.Web.Services is not actively maintained in the .NET runtime, and isn’t part of the new .NET Core standards. Migrating to WCF makes it possible for us to provide new upgrades like .NET Core compatibility and support for asynchronous API calls using [Tasks](https://msdn.microsoft.com/en-us/library/system.threading.tasks.task(v=vs.110).aspx).

While we’ve tried to keep the interfaces as similar as possible, minor changes to your application are required when upgrading to the new version of the client library.

### Fix your assembly dependencies.

Update your project’s assembly dependency to remove the dependency on System.Web.Services. Add dependency on System.ServiceModel.

### Upgrade your App.config / Web.config.

The SoapListenerExtension has been removed so you no longer need the <soapExtensionTypes> node in App.config. Remove the following lines from your App.config:

    <system.web>
      <webServices>
        <soapExtensionTypes>
          <add type="Google.Api.Ads.Common.Lib.SoapListenerExtension,
               Google.Ads.Common" priority="1" group="0"/>
        </soapExtensionTypes>
      </webServices>
    </system.web>

The `EnableSoapExtension` has also been removed since we no longer use SOAP extensions.

### GZipping doesn’t work on Mono.

The `EnableGzipCompression` flag no longer works on Mono. If you try to set it to true, an exception will be thrown.

### All service classes are now Disposable.

All service classes extend `ClientBase<TChannel>`, which implements `IDisposable` interface. Once you finish using a service instance, we recommend disposing the service instance. E.g.

    // Get the CampaignService.      
    using (CampaignService campaignService =
       (CampaignService)user.GetService(AdWordsService.v201708.CampaignService)) {
       // Make your API calls.
       // ...
    }

### LastRequest and LastResponse have been removed from AdsSoapClient.  
  These properties were used along with a SOAP extension class to enable logging.
  If you need similar behavior, you can implement your own [`IEndpointBehavior`](https://msdn.microsoft.com/en-us/library/system.servicemodel.description.iendpointbehavior(v=vs.110).aspx) and add it to the service:

    // Get the CampaignService.
    CampaignService campaignService =
         (CampaignService)user.GetService(AdWordsService.v201708.CampaignService);
    campaignService.Endpoint.Behaviors.Add(myCustomBehavior);

### AdWords ApiCallEntry no longer holds a reference to the service that made the API call.

The name of the service is still stored as a string in the `ApiCallEntry`, for example, `"CampaignService"`.

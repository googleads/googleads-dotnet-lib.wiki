Starting in v23.0.0 this library has support for .NET Standard 2.0. There are some current limitations when using this library on .NET Core 2.0.

## No support for built-in logging
This library's built-in logging capability is not currently supported. As an alternative, you can add custom logging by adding implementing your own [`IEndpointBehavior`](https://msdn.microsoft.com/en-us/library/system.servicemodel.description.iendpointbehavior(v=vs.110).aspx) and adding it to the service:

    // Get the CampaignService.
    CampaignService campaignService =
         (CampaignService)user.GetService(AdWordsService.v201708.CampaignService);
    campaignService.Endpoint.EndpointBehaviors.Add(myCustomBehavior);

## No support for proxies
This library uses WCF which has [limited proxy support](https://github.com/dotnet/wcf/issues/1592) in .NET Core 2.0. 
Support is planned for .NET Core 2.1.
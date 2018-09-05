# DFP to Ad Manager rebrand guide


## Overview

DoubleClick for Publishers was [recently renamed](https://www.blog.google/products/admanager/introducing-google-ad-manager/) to Google Ad Manager. To be consistent with these changes, we've updated our example code and refactored type names throughout this library. You'll only need to make a few small changes to upgrade your existing code. 


## What changed?

The namespace `Google.Api.Ads.Dfp `was renamed to `Google.Api.Ads.AdManager`.

The App.config section `<DfpApi>` was renamed `<AdManagerApi>`

The following classes were renamed:


<table>
  <tr>
   <td><strong>Old name</strong>
   </td>
   <td><strong>New name</strong>
   </td>
  </tr>
  <tr>
   <td><code>DfpSoapHeader</code>
   </td>
   <td><code>AdManagerSoapHeader</code>
   </td>
  </tr>
  <tr>
   <td><code>DfpAppConfig</code>
   </td>
   <td><code>AdManagerAppConfig</code>
   </td>
  </tr>
  <tr>
   <td><code>DfpAuthorizationMethod</code>
   </td>
   <td><code>AdManagerAuthorizationMethod</code>
   </td>
  </tr>
  <tr>
   <td><code>DfpSoapHeaderInspector</code>
   </td>
   <td><code>AdManagerSoapHeaderInspector</code>
   </td>
  </tr>
  <tr>
   <td><code>DfpException</code>
   </td>
   <td><code>AdManagerException</code>
   </td>
  </tr>
  <tr>
   <td><code>DfpApiException</code>
   </td>
   <td><code>AdManagerApiException</code>
   </td>
  </tr>
  <tr>
   <td><code>DfpServiceFactory</code>
   </td>
   <td><code>AdManagerServiceFactory</code>
   </td>
  </tr>
  <tr>
   <td><code>DfpServiceSignature.cs</code>
   </td>
   <td><code>AdManagerServiceSignature</code>
   </td>
  </tr>
  <tr>
   <td><code>DfpSoapClient</code>
   </td>
   <td><code>AdManagerSoapClient</code>
   </td>
  </tr>
  <tr>
   <td><code>DfpServiceFactory</code>
   </td>
   <td><code>AdManagerServiceFactory</code>
   </td>
  </tr>
  <tr>
   <td><code>DfpUser </code>
   </td>
   <td><code>AdManagerUser</code>
   </td>
  </tr>
  <tr>
   <td><code>DfpService</code>
   </td>
   <td><code>AdManagerService</code>
   </td>
  </tr>
  <tr>
   <td><code>DfpService.V201711</code>
   </td>
   <td><code>AdManagerService.V201711</code>
   </td>
  </tr>
  <tr>
   <td><code>DfpService.V201802</code>
   </td>
   <td><code>AdManagerService.V201802</code>
   </td>
  </tr>
  <tr>
   <td><code>DfpService.V201805</code>
   </td>
   <td><code>AdManagerService.V201805</code>
   </td>
  </tr>
</table>


Note: The nuget package name is not changing and will continue to be Google.Dfp<span style="color:#0d904f;">.</span>


## How to migrate

1. In your App.config or other configuration file, rename the DfpApi section to AdManager Api.` `The property keys and values should remain unchanged. Alternatively, if you are using Google.Api.Ads.Dfp.Lib.DfpAppConfig programmatically, use Google.Api.Ads.AdManager.Lib.AdManagerAppConfig instead. 

Failure to make this change will cause an error like:
```
Parameter name: Looks like your application is not configured to use OAuth2 properly. Required OAuth2 parameter RefreshToken is missing. You may run Common\\Utils\\OAuth2TokenGenerator.cs to generate a default OAuth2 configuration."
```

2. Change using statements from `using Google.Api.Ads.Dfp.Lib to using Google.Api.Ads.AdManager.Lib`

Failure to make this change will cause an error like:


```
The type or namespace name 'Dfp' does not exist in the namespace 'Google.Api.Ads' (are you missing an assembly reference?) 
```


3. Change usage of `DfpUser` to `AdManagerUser`.

Failure to make this change will cause an error like:


```
The type or namespace name 'DfpUser' could not be found (are you missing an assembly reference?) 
```


4. When instantiating services, change usage of `DfpServices.v201805.LineItemService` and similar to `AdManagerServices.v201805.LineItemService` and similar. 

Alternatively, use the new generic method to retrieve a service without a ServiceSignature or casting:


```
using (LineItemService lineItemService = adManagerUser.GetService<LineItemService>()) {
	// Business as usual
}
```


Failure to make this change will cause an error like:


```
The type or namespace name 'DfpServices' could not be found (are you missing an assembly reference?) 
```


5. If you catch `DfpException` or `DfpApiException`, replace them with `AdManagerException` and `AdManagerApiException` respectively.


```
The type or namespace name 'DfpException' could not be found (are you missing an assembly reference?) 
```


<span style="color:#212121;">For questions about this or any other API changes, reach out to us on the [Ad Manager API forums](https://groups.google.com/forum/#!forum/google-doubleclick-for-publishers-api)<span style="color:#212121;">.</span></span>

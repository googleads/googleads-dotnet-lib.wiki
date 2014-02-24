#Overview
While using AdWords API v201309 with .NET languages (C#, VB.NET, etc.), we recommend you to use the AdWords API .NET client library. But in case you don't want to use the client library, but rather want to write your own custom solution, this document explains how you can get that done. All the code samples are written in C#, but can be easily translated to VB.NET or Managed C++.

#Getting an OAuth2 token
AdWords API uses OAuth2 as its primary authentication mechanism. You can learn more about Google's support of OAuth2 at https://developers.google.com/accounts/docs/OAuth2. AdWords API supports web flow, installed application flow and service account flows for OAuth2. The OAuth2 scope for AdWords API is
```
https://adwords.google.com/api/adwords/
```
There are several open source libraries that provide OAuth2 implementation, DotNet OpenAuth is a typical example. Implementing OAuth2 protocol on your own is not recommended, if you don't want to use a client library for OAuth2, you can take a look at https://code.google.com/p/google-api-adwords-dotnet/source/browse/src/Common/Lib/OAuth2ProviderForApplications.cs

#Making an API call
##Option 1: Make a raw API call
If you want to stick to raw HTTP calls and choose not to use SOAP code generators (like `wsdl.exe`) or any SOAP framework provided by Microsoft .NET, then you can construct the raw SOAP xml and POST it to the appropriate webservice endpoint. For example, the following C# code snippet shows how to create a campaign using a raw HTTP POST to `v201309` `CampaignService`.
```
private static void CreateCampaign() {
  string authToken = GetOAuth2AccessToken();
  string requestXml = string.Format(@"
      <?xml version='1.0' encoding='utf-8'?>
      <soap:Envelope xmlns:soap='http://schemas.xmlsoap.org/soap/envelope/'
          xmlns:xsi='http://www.w3.org/2001/XMLSchema-instance'
          xmlns:xsd='http://www.w3.org/2001/XMLSchema'>
        <soap:Header>
          <RequestHeader xmlns='https://adwords.google.com/api/adwords/cm/v201309'>
            <authToken>{0}</authToken>
            <clientCustomerId>{1}</clientCustomerId>
            <developerToken>{2}</developerToken>
            <userAgent>{3}</userAgent>
          </RequestHeader>
        </soap:Header>
        <soap:Body>
          <mutate xmlns='https://adwords.google.com/api/adwords/cm/v201309'>
            <operations>
              <operator>ADD</operator>
              <operand>
                <name>Interplanetary Cruise#111</name>
                <status>PAUSED</status>
                <budget>
                  <period>DAILY</period>
                  <amount>
                    <microAmount>50000000</microAmount>
                  </amount>
                  <deliveryMethod>STANDARD</deliveryMethod>
                </budget>
                <biddingStrategy xsi:type='ManualCPC' />
              </operand>
            </operations>
          </mutate>
        </soap:Body>
      </soap:Envelope>",
      authToken, "INSERT_CLIENT_CUSTOMER_ID_HERE",
      "INSERT_DEVELOPER_TOKEN_HERE", "INSERT_USERAGENT_HERE").Trim();
 
  WebRequest webRequest = HttpWebRequest.Create(
      "https://adwords.google.com/api/adwords/cm/v201309/CampaignService");
  webRequest.Method = "POST";
  webRequest.ContentType = "text/xml; charset=utf-8";
  webRequest.Headers.Add("SOAPAction", "");
  byte[] postBytes = Encoding.UTF8.GetBytes(requestXml);
  webRequest.ContentLength = postBytes.Length;
 
  using (Stream strmReq = webRequest.GetRequestStream()) {
    strmReq.Write(postBytes, 0, postBytes.Length);
  }
  try {
    WebResponse response = webRequest.GetResponse();
 
    using (StreamReader reader = new StreamReader(response.GetResponseStream())) {
      string responseXml = reader.ReadToEnd();
      XmlDocument xDoc = new XmlDocument();
      xDoc.LoadXml(responseXml);
      XmlNamespaceManager xmlns = new XmlNamespaceManager(xDoc.NameTable);
      xmlns.AddNamespace("soap", "http://schemas.xmlsoap.org/soap/envelope/");
      xmlns.AddNamespace("v201309", "https://adwords.google.com/api/adwords/cm/v201309");
      XmlElement faultNode =
          (XmlElement) xDoc.SelectSingleNode("soap:Envelope/soap:Body/soap:Fault", xmlns);
      if (faultNode != null) {
        // Something went wrong with API call. Parse faultNode for more details.
      } else {
        XmlElement mutateResponseNode = (XmlElement) xDoc.SelectSingleNode(
            "soap:Envelope/soap:Body/v201309:mutateResponse", xmlns);
        // Parse mutateResponseNode contents to get the campaign id.
      }
    }
  } catch (WebException ex) {
    throw new ApplicationException("Could not make Api call.", ex);
  }
}
```
The benefit of this approach is that you have finer control over items like SOAP request or response xmls, the underlying HTTP connection and its settings, etc. The downside is that you will end up doing a lot of plumbing code like constructing the request xml, parsing the response xml, etc.

##Option 2: Use a wsdl code generator (wsdl.exe) and Microsoft .NET SOAP classes
This is the approach taken by most developers, given the amount of support that Microsoft .NET framework provides for making SOAP calls. However, Visual Studio doesn't generate a stub class that can readily be used by any C# program (details are discussed later in this document). The alternative is to run `wsdl.exe` from command line, generate the stub classes, modify them appropriately and then include it in your project. Some of these incompatibilities and suggested workarounds are discussed below. Note that some of them are required fixes, whereas others are optional, nice-to-have items.

###a. Xml namespace collision between SoapHeader class and System.Web.Services.Protocols.SoapHeader
This is likely the first error you will run into if you add a web reference to the AdWords API service from within Visual Studio and try to make an API call. The issue manifests itself as a runtime exception. You will get `InvalidOperationException` with the error message like: `"Method CampaignService.get cannot be reflected."`. If you dig into the `innerException`, you will find that `"There was an error reflecting 'SoapHeader'."`. This itself doesn't tell you much, so let's take a look at `Reference.cs` generated by Visual Studio.
```
/// <remarks/>
[System.CodeDom.Compiler.GeneratedCodeAttribute("System.Xml", "2.0.50727.3082")]
[System.SerializableAttribute()]
[System.Diagnostics.DebuggerStepThroughAttribute()]
[System.ComponentModel.DesignerCategoryAttribute("code")]
[System.Xml.Serialization.XmlTypeAttribute(Namespace="https://adwords.google.com/api/adwords/cm/v201309")]
[System.Xml.Serialization.XmlRootAttribute("RequestHeader",
    Namespace="https://adwords.google.com/api/adwords/cm/v201309", IsNullable=false)]
public partial class SoapHeader : System.Web.Services.Protocols.SoapHeader {
  private string authTokenField;
  ...
}
```
So, we have a class named `SoapHeader` derived from another class named `SoapHeader`. May be `XmlSerializer` doesn't like this. A quick code snippet confirms this theory.
```
XmlSerializer serializer = new XmlSerializer(typeof(ConsoleApplication3.com.google.adwords.SoapHeader));
```
This throws the following exception:
```
System.InvalidOperationException: There was an error reflecting type 'ConsoleApplication3.com.google.adwords.SoapHeader'.

Types 'System.Web.Services.Protocols.SoapHeader' and 'ConsoleApplication3.com.google.adwords.SoapHeader'
both use the XML type name, 'SoapHeader', from namespace
'https://adwords.google.com/api/adwords/cm/v201309'. Use XML attributes to specify a unique XML name
and/or namespace for the type.
```

A quick search on Google brings up this article that explains the issue:

To summarize, `XmlSerializer` requires that two classes with same name should not just be in 2 different namespaces, they should also be in two different xml namespaces. The suggested workaround from the article is to add an [XmlTypeAttribute](http://msdn.microsoft.com/en-us/library/system.xml.serialization.xmltypeattribute.aspx XmlTypeAttribute) to define a new xml namespace for the duplicate type. But since our class is derived from `SoapHeader` (a framework class which we have no control upon), that fix won't work. The alternate workaround (i.e. rename our class) works.

```
/// <remarks/>
[System.CodeDom.Compiler.GeneratedCodeAttribute("System.Xml", "2.0.50727.3082")]
[System.SerializableAttribute()]
[System.Diagnostics.DebuggerStepThroughAttribute()]
[System.ComponentModel.DesignerCategoryAttribute("code")]
[System.Xml.Serialization.XmlTypeAttribute(Namespace="https://adwords.google.com/api/adwords/cm/v201309")]
public partial class RequestHeader : System.Web.Services.Protocols.SoapHeader {
  private string applicationTokenField;
  private string authTokenField;
  ...
}
```
###b. wsdl.exe doesn't generate some types properly.
This issue shows up in `TargetingIdeaService`, `BulkMutateJobService` and `GeoLocationService`. For instance, the generated stub class for `BulkMutateJobService` throws the following exception at runtime:

```
Unable to generate a temporary class (result=1).
error CS0030: Cannot convert type 'ConsoleApplication3.com.google.adwords2.OperationResult[]' to
'ConsoleApplication3.com.google.adwords2.OperationResult'
error CS0029: Cannot implicitly convert type 'ConsoleApplication3.com.google.adwords2.OperationResult'
to 'ConsoleApplication3.com.google.adwords2.OperationResult[]'
```
The issue here is that `wsdl.exe` tries to simplify the generated code by collapsing some types into simpler types and modifying the related types appropriately. Unfortunately, the resultant code doesn't work properly at runtime. The case is best explained by the following example:

####Expected code
```
public partial class BulkMutateResult {
  private int partIndexField;
  private bool partIndexFieldSpecified;
  private OperationStreamResult[] operationStreamResultsField;
  ...
}
 
public partial class OperationStreamResult {
  private OperationResult[] operationResultsField;
}
```
####Simplified code
```
public partial class BulkMutateResult {
  private int partIndexField;
  private bool partIndexFieldSpecified;
  private OperationResult[][] operationStreamResultsField;
  ...
}
```
In this case, wsdl.exe decided that since `OperationStreamResult` is a type that has only one field, it is safe to ignore the type and convert every reference of `OperationStreamResult` into an `OperationResult[]`. Unfortunately, this optimization triggers another issue with `XmlSerializer`, where it cannot deserialize a jagged array unless the serialization type of jagged array elements is mentioned properly.

To fix this issue, you need to modify the wsdl so as to break the optimization condition. In this approach, you need to download the wsdl, identify all complex types which have only one member variable, and add a dummy element to that type. For instance, the changes made to `OperationStreamResult` definition in `BulkMutateJobService.wsdl` are highlighted.
```
<complexType name="OperationStreamResult">
  <sequence>
    <element maxOccurs="unbounded" minOccurs="0"
      name="operationResults" type="tns:OperationResult">
    </element>
    <element maxOccurs="1" minOccurs="1" name="dummy" type="xsd:string"  xmlns="http://www.w3.org/2001/XMLSchema"/>
  </sequence>
</complexType>
```
Unfortunately, `wsdl.exe` doesn't provide a command line flag to turn off this behaviour.

###c. Visual Studio doesn't reuse types from different wsdls.
AdWords API is designed to reuse types from various webservices as much as possible. However, Visual Studio can only generate code from one wsdl at a time, so you will end up with a lot of duplicate classes. While this will not prevent you from making an API call, you will end up fully qualifying (as opposed to importing namespaces with using keyword) most of the AdWords API types if you use more than a service in your application.

Fortunately, `wsdl.exe` provides a command line flag named `/sharetypes` which will allow you to combine common types from multiple wsdls. For instance, if you want to reuse types from `CampaignService` and `AdGroupService`, the command to run is:

```
wsdl.exe /sharetypes /out:AdWordsApi.cs https://adwords.google.com/api/adwords/cm/v201309/CampaignService?wsdl \
   https://adwords.google.com/api/adwords/cm/v201309/AdGroupService?wsdl 
```

While this works fine, it also introduces two additional issues.

####a. Order of wsdls in the command line matters
`wsdl.exe` tends to drop derived types in wsdls if it has encountered the basetype in an earlier wsdl. This is best illustrated using the following example:

`Criterion` has 3 classes derived from it, namely `Keyword`, `Placement` and `ContentLabel`. `AdGroupCriterionService` has the definition of `Criterion`, `Keyword` and `Placement`. `CampaignCriterionService` has definition of `Criterion`, `Keyword`, `Placement` and `ContentLabel`. So if you run `wsdl.exe` as

```
wsdl.exe /sharetypes /out:AdWordsApi.cs https://.../AdGroupCriterionService?wsdl https://.../CampaignCriterionService?wsdl 
```

then `wsdl.exe` doesn't generate the stub classes for `ContentLabel`. However, running it as

```
wsdl.exe /sharetypes /out:AdWordsApi.cs https://.../CampaignCriterionService?wsdl https://.../AdGroupCriterionService?wsdl 
```

generates all the types.

Fortunately, `MutateJobService` refers to all the individual types defined in other campaign management services. So making it the first parameter should address this issue, at least for all services under `/cm/` and `/job` namespaces.

####b. RequestHeader and ResponseHeader classes aren't generated properly
When making an API request to a particular service, AdWords API expects the `RequestHeader` node to be in the same namespace as the service, and the inner nodes to be in `/cm/` namespace. So a typical request to InfoService (in /info/ namespace) looks like this:
```
<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
               xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
               xmlns:xsd="http://www.w3.org/2001/XMLSchema">
  <soap:Header>
    <RequestHeader xmlns="https://adwords.google.com/api/adwords/info/v201309"
                   xmlns:ns2="https://adwords.google.com/api/adwords/cm/v201309">
      <ns2:developerToken>*******</ns2:developerToken>
      ...
    </RequestHeader>
  </soap:Header>
  ...
</soap:Envelope>
```
Note how `<developerToken>` is in `"https://adwords.google.com/api/adwords/cm/v201309"` namespace. The C# generated code looks like:
```
[System.Xml.Serialization.XmlTypeAttribute(Namespace = "https://adwords.google.com/api/adwords/cm/v201309")]
[System.Xml.Serialization.XmlRootAttribute("RequestHeader",
    Namespace = "https://adwords.google.com/api/adwords/cm/v201309", IsNullable = false)]
public partial class RequestHeader : System.Web.Services.Protocols.SoapHeader {
  public string applicationToken {
  ...
  }
  ...
}
```
If you generate stub classes for individual services, then `wsdl.exe` handles this case properly. But when using `/sharetypes` flag, `wsdl.exe` ignores this aspect and generates classes as per the first definition of `RequestHeader` it sees. So your API calls will not work against all services.

There are 2 ways to fix this issue:

a. Create duplicate `RequestHeader` and `ResponseHeader` classes for each unique xml namespace (i.e. `/cm, /job, /o and /info`).
b. Write a custom serialization for `RequestHeader`. `XmlSerializer` allows you to define your own serializer, by removing all `XmlAttributes` and implementing `IXmlSerializable` interface instead. A sample implementation is given below:
```
public class RequestHeader : SoapHeader, IXmlSerializable {
  /// <summary>
  /// The xml namespace under which the members should be serialized.
  /// </summary>
  public string targetNamespace;
 
  /// <summary>
  /// Gets the schema for this object.
  /// </summary>
  public XmlSchema GetSchema() {
    return null;
  }
 
  /// <summary>
  /// Deserialize the object from xml.
  /// </summary>
  public void ReadXml(XmlReader reader) {
    return;
  }
 
  /// <summary>
  /// Serialize the object into an xml.
  /// </summary>
  public void WriteXml(XmlWriter writer) {
    string[] headersToSerialize = {"authToken", "clientCustomerId",
      "developerToken", "userAgent", "validateOnly"};
    foreach (string headerName in headersToSerialize) {
      PropertyInfo propInfo = this.GetType().GetProperty(headerName);
      object value = propInfo.GetValue(this, null);
      if (value != null) {
        if (value is bool) {
          // Since we do custom serialization, remember to send bool
          // in lower case.
          value = value.ToString().ToLower();
        }
 
        if (value is string) {
          // Should not send an empty field (e.g. clientCustomerId) to the server.
          if (string.IsNullOrEmpty(value.ToString())) {
            value = null;
          }
        }
      }
 
      if (value != null) {
        if (String.IsNullOrEmpty(targetNamespace)) {
          writer.WriteElementString(propInfo.Name, value.ToString());
        } else {
          writer.WriteElementString(propInfo.Name, targetNamespace, value.ToString());
        }
      }
    }
  }
}
```
You can obtain the target namespace by looking at `WebServiceBindingAttribute` for the service object.
```
private static string GetDefaultNamespace(SoapHttpClientProtocol service) {
  object[] attributes = service.GetType().GetCustomAttributes(false);
  foreach (object attribute in attributes) {
    if (attribute is WebServiceBindingAttribute) {
      WebServiceBindingAttribute binding = (WebServiceBindingAttribute) attribute;
      return binding.Namespace;
    }
  }
  return "";
}
 
private static string GetRequestHeaderNameSpace(SoapHttpClientProtocol service, string apiVersion) {
  string bindingNs = GetDefaultNamespace(service);
  string delimiter = "/api/adwords/";
  string xmlns = bindingNs.Substring(0, bindingNs.IndexOf(delimiter) + delimiter.Length);
  xmlns += "cm/" + apiVersion;
  if (xmlns == bindingNs) {
    xmlns = "";
  }
  return xmlns;
}
```
Combined, your code will look like:
```
InfoService infoService = new InfoService();
infoService.RequestHeader.TargetNamespace = GetRequestHeaderNameSpace(infoService, "v201309");
...
```
There are 2 additional items to note while writing your own serializer for `RequestHeader`:

1. Do not send any null values to the server.
2. Make sure you serialize bool as true/false, instead of True/False

Finally, note that when using `/sharetypes` flag with `wsdl.exe`, it expects all the wsdl paths to be fully qualified urls. In case you have to download and modify the wsdls locally for some reason, then you need to run the command as

```
wsdl.exe /sharetypes file:///C:/CampaignService.wsdl file:///C:/AdGroupService.wsdl ...
```

Use of absolute path (i.e. `C:\CampaignService.wsdl`) won't work in this case.

###d. wsdl.exe doesn't identify Soap:Fault
Unlike many other Soap libraries, .NET framework doesn't handle `Soap:Fault` properly. Instead of generating stub classes for various exception classes in wsdl and throwing those exception objects, wsdl.exe generates code that throws a `SoapException` or `SoapHeaderException` class. Since AdWords API heavily relies on Soap:Fault, error handling is a pain for .NET developers.

However, since `MutateJobService` uses the various exception objects as return values as well as exception objects, `wsdl.exe` will generate stub classes for all common exception types if you specify `MutateJobService` as one of the service parameters to `wsdl.exe`. The catch is that the generated code still throws `SoapException`, and you have to manually deserialize the code into an `ApiException` object. The following code shows how it can be done.

```
private static ApiException GetApiException(SoapHttpClientProtocol service, SoapException ex) {
  string defaultNs = GetDefaultNamespace(service);
  ApiException retVal = null;
 
  if (!string.IsNullOrEmpty(defaultNs)) {
    // Extract the ApiExceptionFault node.
    XmlNamespaceManager xmlns = new XmlNamespaceManager(ex.Detail.OwnerDocument.NameTable);
    xmlns.AddNamespace("api", defaultNs);
    XmlElement faultNode = (XmlElement) ex.Detail.SelectSingleNode(
        "api:ApiExceptionFault", xmlns);
 
    if (faultNode != null) {
      // Make a stream out of the node contents.
      MemoryStream memStream = new MemoryStream();
      byte[] bytes = Encoding.UTF8.GetBytes(faultNode.OuterXml);
      memStream.Write(bytes, 0, bytes.Length);
      memStream.Seek(0, SeekOrigin.Begin);
 
      try {
        // Manually deserialize the stream contents into an ApiException object.
        Type ApiExceptionType = typeof(ApiException);
 
        if (ApiExceptionType != null) {
          XmlSerializer serializer = new XmlSerializer(ApiExceptionType,
              new XmlAttributeOverrides(), new Type[] { },
              new XmlRootAttribute("ApiExceptionFault"), defaultNs);
 
          retVal = (ApiException) serializer.Deserialize(memStream);
        }
      } catch (Exception) {
        // deserialization failed, but we can safely ignore it.
      }
    }
  }
  return retVal;
}
```
Now, your API calls will look like:
```
try {
  service.get(null);
} catch (SoapException ex) {
  ApiException apiException = GetApiException(service, ex);
  if (apiException != null) {
    foreach (ApiError error in apiException.errors) {
      if (error is PolicyViolationError) {
        // handle policy violation
      } else if (error is AuthorizationError) {
        // handle authorization error
      }
      // and so on...
    }
  }
}
```
You still can't catch the right exception object, but at this stage, it would be easy to map certain types of `ApiError` objects to a custom exception in your application.

###e. wsdl.exe doesn't provide a mechanism for logging SOAP Xml
`wsdl.exe` doesn't provide a direct way to log the outgoing and incoming SOAP xml. While this is not a common requirement for many applications, this is a nice-to-have feature in your application, so you can probably debug a hard-to-catch error on your production server.

The .NET SOAP framework allows you to intercept outgoing and incoming SOAP messages using `SoapExtensions`. http://msdn.microsoft.com/en-us/library/esw638yk(VS.71).aspx gives a nice introduction on how this may be done. A few things to keep in mind while writing a logger are:

a. A single SoapExtension object may be reused by the framework for multiple API calls. So it is probably a bad idea to add static member variables to this class, or make assumptions about the values of member variables.
b. Make sure you are logging only your messages. This is relevant if you are writing an ASP.NET webservice, but do not want to log your own incoming SOAP messages.
c. If you are writing to a file, beware of file locks when making multithread calls.
d. If you are writing a multithreaded application, make sure you log the SOAP request and response in pairs. Storing xml request in `HttpContext.Current` or `CallContext` will help you pair it with xml response later.

If you are debugging code in your development environment, and just want to capture the SOAP logs, then you probably don't need this solution. You can simply install Fiddler, and it will capture the traffic for you. In case it doesn't, just set the Proxy field of your service to point to http://localhost:8888, the default proxy endpoint for Fiddler.

###f. wsdl.exe doesn't provide a mechanism for accessing the underlying WebRequest
When `wsdl.exe` generates stub code, it derives all service classes from `SoapHttpClientProtocol` class. While you can customize a few aspects of the service object's web connection, the generated code doesn't give you full control to the underlying `WebRequest` object. The following code shows how you can overcome this limitation.

First, create your own service class by extending `SoapHttpClientProtocol`. Now derive all your service classes from this base class. Finally, override the `GetWebRequest` and `GetWebResponse` methods to get hold of the underlying web request and response objects.
```
public class AdWordsApiService : SoapHttpClientProtocol {
  public WebRequest Request {
    get {
      return request;
    }
    set {
      request = value;
    }
  }
 
  public WebResponse Response {
    get {
      return response;
    }
    set {
      response = value;
    }
  }
 
  protected override WebRequest GetWebRequest(Uri uri) {
    request = base.GetWebRequest(uri);
    return request;
  }
 
  protected override WebResponse GetWebResponse(WebRequest request) {
    response = base.GetWebResponse(request);
    return response;
  }
 
  protected override WebResponse GetWebResponse(WebRequest request, IAsyncResult result) {
    response = base.GetWebResponse(request, result);
    return response;
  }
 
  private WebRequest request = null;
  private WebResponse response = null;
}

public partial class MutateJobService : AdWordsApiService {
...
}
```
###g. wsdl.exe doesn't provide a single interception point for AdWords API calls
The stub class generated by `wsdl.exe` doesn't allow you to intercept all API calls to AdWords API server. One way to address this issue is to write a custom base class for your Service classes, and then implement a custom Invoke.
```
public class AdWordsApiService : SoapHttpClientProtocol {
  delegate object[] CallMethod(string methodName, object[] parameters);
 
  protected new object[] Invoke(string methodName, object[] parameters) {
    return Call(methodName, parameters);
  }
 
  protected new IAsyncResult BeginInvoke(string methodName, object[] parameters,
      AsyncCallback callback, object asyncState) {
    CallMethod apiFunction = new CallMethod(Call);
    return apiFunction.BeginInvoke(methodName, parameters, callback, apiFunction);
  }
 
  protected new object[] EndInvoke(IAsyncResult asyncResult) {
    CallMethod apiFunction = (CallMethod) asyncResult.AsyncState;
    return apiFunction.EndInvoke(asyncResult);
  }
 
  private object[] Call(string methodName, object[] parameters) {
    try {
      return base.Invoke(methodName, parameters);
    } catch (SoapException ex) {
      throw GetCustomException(ex);
    }
  }
}
```
One benefit of having a common interception point is that you can now add custom code to handle situations common to all API calls. For instance, the following code shows how to handle `AuthToken` expiration transparently:
```
public class AdWordsApiService : SoapHttpClientProtocol {
  private object[] Call(string methodName, object[] parameters) {
    try {
      return base.Invoke(methodName, parameters);
    } catch (SoapException ex) {
      if (isAuthTokenExpirationException(ex)) {
        // generate fresh auth token, retry call
      } else {
        throw;
      }
    }
  }
 
  private bool isAuthTokenExpirationException(SoapException ex) {
    ApiException apiException = GetApiException(ex);
 
    if (apiException != null) {
      foreach (ApiError error in apiException.errors) {
        if (error is AuthenticationError) {
          AuthenticationError authError = (AuthenticationError) error;
          if (authError.reason == AuthenticationErrorReason.GOOGLE_ACCOUNT_COOKIE_INVALID) {
            return true;
          }
        }
      }
    }
    return false;
  }
}
```
###h. Miscellaneous items
Finally, there are a few minor points to keep in mind while working with AdWords API. mostly because of the name collision between .NET types / keywords.

1. Operation class has a member variable named operator, which conflicts with the keyword "operator" in C#. `wsdl.exe` creates a workaround by naming the variable as @operator, but if your application will be used by multiple programming languages, you might want to consider changing this name to something more acceptable in multiple programming languages.
2. AdWords API has a type named `ApplicationException`, which may cause name conflicts with `System.ApplicationException`. Make sure you fully qualify the types whenever applicable.

##Writing a custom code generator
After seeing so many custom enhancements to an autogenerated code, one would naturally wonder whether it is feasible to make so many changes in their code every time one regenerates the stub classes. An ideal way to address this issue is to have a custom code generator. There are possibly three ways of doing this:

###a. Develop an application that can patch the code generated by wsdl.exe
This is the approach used by AdWords API .NET client library. It post-processes the output from wsdl.exe to patch many of these issues.

###b. Write a code filter for wsdl.exe
`wsdl.exe` allows you to write custom code generator for types of your choice. If you are interested in this option, you can take a look at `SchemaImporterExtension` class in .NET.

###c. Write a code generator to replace wsdl.exe
If you find the above approaches insufficient, you can always choose to write your own code generator. Mono's source code is a nice place to get started. You might wish to start by looking at source code for `wsdl.exe`, `System.Web.Services` and `System.Xml.Serialization`.

#Downloading Reports
To download reports from AdWords API servers, you should send a POST request to https://adwords.google.com//api/adwords/reportdownload/v201309 with an authorization header that contains a valid auth token, a `developerToken` header that contains your approved developer token, and a `clientCustomerId` header that contains the customerId of the client for which this report definition was generated. Also, the POST body should contain the report definition xml as
```
rdxml=url_encoded_report_definition_xml.
```
```
public bool DownloadReportDefinition(string reportDefinitionXml, string authToken,
    string clientCustomerId, string developerToken, string filePath, bool downloadInMicros) {
  Uri downloadUrl = new Uri("https://adwords.google.com/api/adwords/reportdownload/v201309");

  WebRequest request = HttpWebRequest.Create(downloadUrl);
  request.Headers.Add("clientCustomerId: " + clientCustomerId);
  request.Headers.Add("developerToken: " + developerToken);
  request.Headers.Add("Authorization: GoogleLogin auth=" + authToken);
  request.Headers.Add("returnMoneyInMicros: " + downloadInMicros.ToString().ToLower());

  request.Method = "POST";
  request.ContentType = "application/x-www-form-urlencoded";
  using (StreamWriter writer = new StreamWriter(request.GetRequestStream())) {
    writer.Write("__rdxml=" + HttpUtility.UrlEncode(reportDefinitionXml));
  } 

  WebResponse response = null;
  bool success = false;
  try {
    response = request.GetResponse();
    success = true;
  } catch (WebException ex) {
    // The server will return an error code other than 200 if something goes wrong. The actual reason for
    // failure can be found by reading the response.
    response = ex.Response;
  }
  DownloadReportToFile(filePath, response);
  return success;
}

private static void DownloadReportToFile(string filePath, WebResponse response) {
  FileStream outputStream = File.Create(filePath);
  using (Stream responseStream = response.GetResponseStream()) {
    CopyStream(responseStream, outputStream);
  }
  outputStream.Close();
}

private static void CopyStream(Stream sourceStream, Stream targetStream) {
  int bufferSize = 2 << 20;
  byte[] buffer = new byte[bufferSize];

  int bytesRead = 0;
  while ((bytesRead = sourceStream.Read(buffer, 0, bufferSize)) != 0) {
    targetStream.Write(buffer, 0, bytesRead);
  }
}
```
The report definition xml should match the serialized form of `ReportDefinition` type. You could generate a stub class for this type from https://adwords.google.com/api/adwords/reportdownload/v201309/reportDefinition.xsd

#Conclusion
Given the number of SOAP libraries and frameworks available in the market, it is a difficult task to write a SOAP service that works fine across multiple programming languages and frameworks. .NET has strong support for SOAP, and leaves just enough override points to extend the framework when you run into limitations. In this document, I have discussed some of these mechanisms to overcome the bugs and limitations of the framework when working with AdWords API. Hope you found this useful, and that you will provide feedback and additional points on our forum.

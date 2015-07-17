# Overview

We recommend using the Ads API .NET library to make calls to the [AdWords API](https://developers.google.com/adwords/api/), [DoubleClick Ad Exchange Buyer API](https://developers.google.com/ad-exchange/buyer-soap/), [Google's DoubleClick for Publishers API](https://developers.google.com/doubleclick-publishers/), and [DoubleClick for Advertisers API](https://developers.google.com/doubleclick-advertisers/) with .NET languages (C#, VB.NET, etc.). But in case you don't want to use the client library, but rather want to write your own custom solution, this document explains how you can get that done. All the code samples are written in C#, but can be easily translated to VB.NET or Managed C++.

# Getting an OAuth2 token

All the Ads APIs use OAuth2 as its primary authentication mechanism. We support Web flow, Installed application flow and service account flows when using OAuth2. You can learn more about Google's support of OAuth2 at https://developers.google.com/accounts/docs/OAuth2.

The OAuth2 scopes for various Ads APIs are as follows:

<table>
  <tr>
    <th>API</th>
    <th>OAuth2 Scope</th>
  </tr>
  <tr>
    <td>AdWords API</td>
    <td>https://adwords.google.com/api/adwords/</td>
  </tr>
  <tr>
    <td>DoubleClick Ad Exchange Buyer API</td>
    <td>https://adwords.google.com/api/adwords/</td>
  </tr>
  <tr>
    <td>Google's DoubleClick for Publishers API</td>
    <td>https://www.google.com/apis/ads/publisher</td>
  </tr>
  <tr>
    <td>DoubleClick for Advertisers API</td>
    <td>https://www.googleapis.com/auth/dfatrafficking</td>
  </tr>
</table>

We recommend using an open source implementation of OAuth2 like [DotNet OpenAuth](http://dotnetopenauth.net/) instead of implementing the OAuth2 protocol on your own.

# Making an API call

If you want to stick to raw HTTP calls and choose not to use SOAP code generators (like `wsdl.exe`) or any SOAP framework provided by Microsoft .NET, then you can construct the raw SOAP xml and POST it to the appropriate webservice endpoint. Some examples are given below:

## AdWords API: Get all campaigns

```C#
private static void GetAllCampaigns() {
  string accessToken = GetOAuth2AccessToken();
  string requestXml = string.Format(@"
      <?xml version="1.0" encoding="utf-8"?>
        <soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
                       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
                       xmlns:xsd="http://www.w3.org/2001/XMLSchema">
	  <soap:Header>
	    <RequestHeader xmlns="https://adwords.google.com/api/adwords/cm/v201506">
	      <developerToken xmlns="https://adwords.google.com/api/adwords/cm/v201506">{0}</developerToken>
	      <clientCustomerId xmlns="https://adwords.google.com/api/adwords/cm/v201506">{1}</clientCustomerId>
              <userAgent xmlns="https://adwords.google.com/api/adwords/cm/v201506">{2}</userAgent>
	    </RequestHeader>
	  </soap:Header>
          <soap:Body>
            <get xmlns="https://adwords.google.com/api/adwords/cm/v201506">
              <serviceSelector>
                <fields>Id</fields>
                <fields>Name</fields>
                <fields>Status</fields>
                <paging>
                  <startIndex>0</startIndex>
                  <numberResults>500</numberResults>
                </paging>
              </serviceSelector>
             </get>
           </soap:Body>
         </soap:Envelope>",
      "INSERT_CLIENT_CUSTOMER_ID_HERE",
      "INSERT_DEVELOPER_TOKEN_HERE",
      "INSERT_USERAGENT_HERE").Trim();
 
   WebRequest webRequest = HttpWebRequest.Create(
      "https://adwords.google.com/api/adwords/cm/v201506/CampaignService");
  webRequest.Method = "POST";
  webRequest.ContentType = "text/xml; charset=utf-8";
  webRequest.Headers.Add("SOAPAction", "");
  
  if (accessToken != null) {
    webRequest.Headers.Add("Authorization", "Bearer " + accessToken);
  }
  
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
      xmlns.AddNamespace("v201506", "https://adwords.google.com/api/adwords/cm/v201506");
      XmlElement faultNode =
          (XmlElement) xDoc.SelectSingleNode("soap:Envelope/soap:Body/soap:Fault",
               xmlns);
      if (faultNode != null) {
        // Something went wrong with API call. Parse faultNode for more details.
      } else {
        XmlElement mutateResponseNode = (XmlElement) xDoc.SelectSingleNode(
            "soap:Envelope/soap:Body/v201506:mutateResponse", xmlns);
        // Parse mutateResponseNode contents to get the campaign id.
      }
    }
  } catch (WebException ex) {
    throw new ApplicationException("Could not make Api call.", ex);
  }
}
```

## DFP API: Get all users

```C#
private static void GetUsers() {
  string accessToken = GetOAuth2AccessToken();
  string NETWORK_CODE = "INSERT_YOUR_NETWORK_CODE_HERE";
  string APPLICATION_NAME = "INSERT_YOUR_APPLICATION_NAME_HERE";

  string requestXml = string.Format(@"
      <?xml version='1.0' encoding='utf-8'?>
        <soap:Envelope xmlns:soap='http://schemas.xmlsoap.org/soap/envelope/'
            xmlns:xsi='http://www.w3.org/2001/XMLSchema-instance'
            xmlns:xsd='http://www.w3.org/2001/XMLSchema'>
          <soap:Header>
            <RequestHeader xmlns='https://www.google.com/apis/ads/publisher/v201311'>
              <networkCode xmlns='https://www.google.com/apis/ads/publisher/v201311'>{0}</networkCode>
              <applicationName xmlns='https://www.google.com/apis/ads/publisher/v201311'>{1}</applicationName>
              <authentication xsi:type='OAuth' xmlns:xsi='http://www.w3.org/2001/XMLSchema-instance'
                  xmlns='https://www.google.com/apis/ads/publisher/v201311'>
                <parameters>{2}</parameters>
              </authentication>
            </RequestHeader>
          </soap:Header>
          <soap:Body>
            <getUsersByStatement xmlns='https://www.google.com/apis/ads/publisher/v201311'>
              <filterStatement>
                <query>LIMIT 500 OFFSET 0</query>
              </filterStatement>
            </getUsersByStatement>
          </soap:Body>
        </soap:Envelope>",
        NETWORK_CODE, APPLICATION_NAME, accessToken).Trim();
 
  WebRequest webRequest = HttpWebRequest.Create("https://www.google.com/apis/ads/publisher/v201311/UserService");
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
      xmlns.AddNamespace("v201311", "https://www.google.com/apis/ads/publisher/v201311");
      XmlElement faultNode =
          (XmlElement) xDoc.SelectSingleNode("soap:Envelope/soap:Body/soap:Fault", xmlns);
      if (faultNode != null) {
        // Something went wrong with API call. Parse faultNode for more details.
      } else {
        XmlElement mutateResponseNode = (XmlElement) xDoc.SelectSingleNode(
            "soap:Envelope/soap:Body/v201311:getUsersByStatementResponse", xmlns);
        // Parse mutateResponseNode contents to get the campaign id.
      }
    }
  } catch (WebException ex) {
    throw new ApplicationException("Could not make Api call.", ex);
  }
}
```

## DFA API: Get all ad types

```C#
static void Main(string[] args) {
  string accessToken = GetOAuth2AccessToken();
  string userName = "ENTER_YOUR_USER_NAME_HERE";
  string applicationName = "ENTER_YOUR_APPLICATION_NAME_HERE";

  string loginToken = GetLoginToken(userName, accessToken, applicationName);
  GetAdTypes(userName, loginToken, applicationName);
}

private static void GetAdTypes(string userName, string loginToken, string applicationName) {
  string requestXml = string.Format(@"
    <?xml version='1.0' encoding='utf-8'?>
      <soap:Envelope xmlns:soap='http://schemas.xmlsoap.org/soap/envelope/'
                     xmlns:soapenc='http://schemas.xmlsoap.org/soap/encoding/'
                     xmlns:tns='http://www.doubleclick.net/dfa-api/v1.19'
                     xmlns:types='http://www.doubleclick.net/dfa-api/v1.19/encodedTypes'
                     xmlns:xsi='http://www.w3.org/2001/XMLSchema-instance'
                     xmlns:xsd='http://www.w3.org/2001/XMLSchema'>
        <soap:Header>
          <wsse:Security xmlns:soap='http://schemas.xmlsoap.org/soap/envelope/'
                         xmlns:wsse='http://docs.oasis-open.org/wss/2004/01/oasis-200401-wss-wssecurity-secext-1.0.xsd'
                         soap:mustUnderstand='1'>
            <wsse:UsernameToken>
              <wsse:Username>{0}</wsse:Username>
              <wsse:Password>{1}</wsse:Password>
            </wsse:UsernameToken>
          </wsse:Security>
          <tns:RequestHeader xmlns:tns='http://www.doubleclick.net/dfa-api/v1.19'>
            <tns:applicationName>{2}</tns:applicationName>
          </tns:RequestHeader>
        </soap:Header>
        <soap:Body soap:encodingStyle='http://schemas.xmlsoap.org/soap/encoding/'>
          <tns:getAdTypes/>
        </soap:Body>
      </soap:Envelope>",
      userName, loginToken, applicationName).Trim();

  string responseXml = MakeSoapCall(
     "https://advertisersapi.doubleclick.net/v1.19/api/dfa-api/ad",
      null,
      requestXml);

  // Parse the xml and display the results.
}

private static string GetLoginToken(string userName, string accessToken,
    string applicationName) {
  string requestXml = string.Format(@"
      <?xml version='1.0' encoding='utf-8'?>
      <soap:Envelope xmlns:soap='http://schemas.xmlsoap.org/soap/envelope/'
                     xmlns:soapenc='http://schemas.xmlsoap.org/soap/encoding/'
                     xmlns:tns='http://www.doubleclick.net/dfa-api/v1.19'
                     xmlns:types='http://www.doubleclick.net/dfa-api/v1.19/encodedTypes'
                     xmlns:xsi='http://www.w3.org/2001/XMLSchema-instance'
                     xmlns:xsd='http://www.w3.org/2001/XMLSchema'>
        <soap:Header>
          <tns:RequestHeader xmlns:tns='http://www.doubleclick.net/dfa-api/v1.19'>
            <tns:applicationName>{0}</tns:applicationName>
          </tns:RequestHeader>
        </soap:Header>
        <soap:Body soap:encodingStyle='http://schemas.xmlsoap.org/soap/encoding/'>
          <tns:authenticate>
            <username xsi:type='xsd:string'>{1}</username>
          </tns:authenticate>
        </soap:Body>
      </soap:Envelope>",
      applicationName, userName).Trim();

  string responseXml = MakeSoapCall(
      "https://advertisersapi.doubleclick.net/v1.19/api/dfa-api/login",
      accessToken,
      requestXml);

  XmlDocument xDoc = new XmlDocument();
  xDoc.LoadXml(responseXml);

  return xDoc.DocumentElement.SelectSingleNode("descendant::token").InnerText;
}

private static string MakeSoapCall(string url, string accessToken, string requestXml) {
  WebRequest webRequest = HttpWebRequest.Create(url);
  webRequest.Method = "POST";
  webRequest.ContentType = "text/xml; charset=utf-8";
  webRequest.Headers.Add("SOAPAction", "");
  if (accessToken != null) {
    webRequest.Headers.Add("Authorization", "Bearer " + accessToken);
  }

  byte[] postBytes = Encoding.UTF8.GetBytes(requestXml);
  webRequest.ContentLength = postBytes.Length;

  using (Stream strmReq = webRequest.GetRequestStream()) {
    strmReq.Write(postBytes, 0, postBytes.Length);
  }
  WebResponse response = null;
  try {
    response = webRequest.GetResponse();
  } catch (WebException e) {
    if (e.Response != null) {
      response = e.Response;
    } else {
      throw;
    }
  }

  using (StreamReader reader = new StreamReader(response.GetResponseStream())) {
    string responseXml = reader.ReadToEnd();
    XmlDocument xDoc = new XmlDocument();
    xDoc.LoadXml(responseXml);
    XmlNamespaceManager xmlns = new XmlNamespaceManager(xDoc.NameTable);
    xmlns.AddNamespace("soap", "http://schemas.xmlsoap.org/soap/envelope/");
    XmlElement faultNode =
        (XmlElement) xDoc.SelectSingleNode("soap:Envelope/soap:Body/soap:Fault", xmlns);
    if (faultNode != null) {
      // Something went wrong with API call. Parse faultNode for more details.
      throw new Exception(string.Format("Something went wrong. See the xml. \n{0}",
          faultNode.OuterXml));
    } else {
      return responseXml;
    }
  }
}
```

## Using wsdl.exe

This is the approach taken by most developers, given the amount of support that Microsoft .NET framework provides for making SOAP calls. However, Visual Studio doesn't generate a stub class that can readily be used by a C# program for AdWords, AdXBuyer and DFP APIs. You need to edit the auto-generated code by hand to make it work properly with your code. A detailed discussion of the required changes and workarounds is beyond the scope of this guide.

Visual Studio can generate correct stub classes for DFA API wsdls, but it uses WSE3 extensions that aren’t supported in Mono.

## Downloading AdWords API Reports

To download reports from AdWords API servers, you should send a `POST` request to `https://adwords.google.com//api/adwords/reportdownload/{version}` with an authorization header that contains a valid OAuth2 access token, a `developerToken` header that contains your approved developer token, and a `clientCustomerId` header that contains the customerId of the client for which this report definition was generated. Also, the POST body should contain the report definition xml as `rdxml=url_encoded_report_definition_xml`. The code snippet is given below.

```C#
public bool DownloadReportDefinition(string reportDefinitionXml,
    string accessToken, string clientCustomerId, string developerToken,
    string filePath, string version) {
  Uri downloadUrl = 
     new Uri("https://adwords.google.com/api/adwords/reportdownload/" +
         version);

  WebRequest request = HttpWebRequest.Create(downloadUrl);
  request.Headers.Add("clientCustomerId: " + clientCustomerId);
  request.Headers.Add("developerToken: " + developerToken);
  request.Headers.Add("Authorization: Bearer " + accessToken);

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
    // The server will return an error code other than 200 if something
    // goes wrong. The actual reason fo failure can be found by reading
    // the response.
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

The report definition xml should match the serialized form of `ReportDefinition` type. You could generate a stub class for this type from https://adwords.google.com/api/adwords/reportdownload/{version}/reportDefinition.xsd
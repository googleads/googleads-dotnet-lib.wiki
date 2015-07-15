Welcome to the googleads-dotnet-lib wiki! Here are some useful links to get you started.

# README

The README file for the library can be found [here](https://github.com/googleads/googleads-dotnet-lib/blob/master/README.md). This file contains instructions on how to download and setup the library in your project from [nuget](https://github.com/googleads/googleads-dotnet-lib/blob/master/README.md#nuget-distribution), [a binary distribution](https://github.com/googleads/googleads-dotnet-lib/blob/master/README.md#binary-distribution), or compile the library [from source distribution](https://github.com/googleads/googleads-dotnet-lib/blob/master/README.md#source-distribution).

# End-to-End demo applications

We have end-to-end ASP.NET applications for [AdWords API](https://github.com/googleads/googleads-dotnet-lib/tree/master/examples/AdWords/CSharp/OAuth), [DFP API](https://github.com/googleads/googleads-dotnet-lib/tree/master/examples/Dfp/CSharp/OAuth) and [DFA API](https://github.com/googleads/googleads-dotnet-lib/tree/master/examples/Dfa/CSharp/OAuth).

# OAuth2

All Ads APIs use OAuth2 as its authentication mechanism. We have multiple guides on this topic, and recommend reading them in the following order.
-  [How to create an OAuth2 client ID and secret](https://github.com/googleads/googleads-dotnet-lib/wiki/How-to-create-OAuth2-client-id-and-secret): Refer to the Google Developer Console walkthrough guide to create an OAuth2 client ID and secret.
-  If your application works only with one Google login account, then you can generate OAuth2 credentials for that account using [OAuth2 Token Generator](https://github.com/googleads/googleads-dotnet-lib/wiki/Using-OAuthTokenGenerator).
-  If your application does an end-to-end integration and accepts user credentials at runtime, then you'd need to know more about how OAuth2 works in the client library. Refer to our detailed [OAuth2 guide](https://github.com/googleads/googleads-dotnet-lib/wiki/Using-OAuth2) as well as demo applications to learn more details.

# Configuring the client library

Refer to our [App.config guide](https://github.com/googleads/googleads-dotnet-lib/wiki/Understanding-App.config) for details on how to configure the Ads client library. If you want to keep your configuration in a separate file, here are some [instructions](https://github.com/googleads/googleads-dotnet-lib/wiki/Understanding-App.config) on how to do so.

# Logging

Ads API libraries can log the details of the API calls you make to Google Ads servers. These logs come handy when troubleshooting various API issues. See our [Logging guide](https://github.com/googleads/googleads-dotnet-lib/wiki/How-to-capture-SOAP-messages) as well as App.config [configuration section](https://github.com/googleads/googleads-dotnet-lib/wiki/Understanding-App.config#logging) for more details.

# Utilities

The client libraries have additional utilities to make your coding experience simpler. Here are the relevant guides.

-  ReportUtilities: https://github.com/googleads/googleads-dotnet-lib/wiki/Downloading-Reports

# How to contribute

See [this guide](https://github.com/googleads/googleads-dotnet-lib/wiki/How-to-become-a-contributor-and-submit-patches) for instructions on how to become a contributor to the client library.

# NoClientLibrary

If you are interested in making API calls without using the client library, then you can refer to your [NoClientLibrary wiki](https://github.com/googleads/googleads-dotnet-lib/wiki/NoClientLibrary). There are specific sections on [getting an OAuth2 token](https://github.com/googleads/googleads-dotnet-lib/wiki/NoClientLibrary#getting-an-oauth2-token), making calls to [AdWords API services](https://github.com/googleads/googleads-dotnet-lib/wiki/NoClientLibrary#adwords-api-create-a-campaign) and [reports](https://github.com/googleads/googleads-dotnet-lib/wiki/NoClientLibrary#downloading-adwords-api-reports), [DFP API services](https://github.com/googleads/googleads-dotnet-lib/wiki/NoClientLibrary#dfp-api-get-all-users) and [DFA API services](https://github.com/googleads/googleads-dotnet-lib/wiki/NoClientLibrary#dfa-api-get-all-ad-types).


AdWords Utilities: Documentation about how to use existing AdWords helper classes
OAuth2: Using OAuth2.0 in Ruby Client Library
Contributing: How to contribute to the project
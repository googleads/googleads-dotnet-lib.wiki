Welcome to the googleads-dotnet-lib wiki! Here are some useful links to get you started.

# README

The README file for the library can be found [here](https://github.com/googleads/googleads-dotnet-lib/blob/master/README.md). This file contains instructions on how to download and setup the library in your project from [nuget](https://github.com/googleads/googleads-dotnet-lib/blob/master/README.md#nuget-distribution), [a binary distribution](https://github.com/googleads/googleads-dotnet-lib/blob/master/README.md#binary-distribution), or compile the library [from source distribution](https://github.com/googleads/googleads-dotnet-lib/blob/master/README.md#source-distribution).

# End-to-End demo applications

We have end-to-end ASP.NET applications for [AdWords API](https://github.com/googleads/googleads-dotnet-lib/tree/master/examples/AdWords/CSharp/OAuth) and [Google Ad Manager API](https://github.com/googleads/googleads-dotnet-lib/tree/master/examples/AdManager/CSharp/OAuth).

# OAuth2

All the Ads APIs use OAuth2 as authentication mechanism. Refer to one of the following wiki articles depending on your use case.

- [API access on behalf of your clients (web-flow)](https://github.com/googleads/googleads-dotnet-lib/wiki/API-access-on-behalf-of-your-clients-(web-flow))
- [API access using own credentials (installed-application-flow)](https://github.com/googleads/googleads-dotnet-lib/wiki/API-access-using-own-credentials-(installed-application-flow))
- [API access using own credentials (server-to-server-flow)](https://github.com/googleads/googleads-dotnet-lib/wiki/API-access-using-own-credentials-(server-to-server-flow))

# Configuring the client library

Refer to our [App.config guide](https://github.com/googleads/googleads-dotnet-lib/wiki/Understanding-App.config) for details on how to configure the Ads client library. If you want to keep your configuration in a separate file, here are some [instructions](https://github.com/googleads/googleads-dotnet-lib/wiki/Specifying-separate-App.config-for-client-library) on how to do so.

# Logging

Ads API libraries can log the details of the API calls you make to Google Ads servers. These logs come handy when troubleshooting various API issues. See our [Logging guide](https://github.com/googleads/googleads-dotnet-lib/wiki/How-to-capture-SOAP-messages) as well as App.config [configuration section](https://github.com/googleads/googleads-dotnet-lib/wiki/Understanding-App.config#logging) for more details.

# Utilities

The client libraries have additional utilities to make your coding experience simpler. Here are the relevant guides.

- ReportUtilities: https://github.com/googleads/googleads-dotnet-lib/wiki/Downloading-Reports
- Selectors: https://github.com/googleads/googleads-dotnet-lib/wiki/Working-with-Selectors
- BatchJobUtilities: https://github.com/googleads/googleads-dotnet-lib/wiki/BatchJobUtilities
- Product partitions: https://github.com/googleads/googleads-dotnet-lib/wiki/Working-with-Product-Partition-Trees

# How to contribute

See [this guide](https://github.com/googleads/googleads-dotnet-lib/wiki/How-to-become-a-contributor-and-submit-patches) for instructions on how to become a contributor to the client library.

# NoClientLibrary

If you are interested in making API calls without using the client library, then you can refer to your [NoClientLibrary wiki](https://github.com/googleads/googleads-dotnet-lib/wiki/NoClientLibrary). There are specific sections on [getting an OAuth2 token](https://github.com/googleads/googleads-dotnet-lib/wiki/NoClientLibrary#getting-an-oauth2-token), making calls to [AdWords API services](https://github.com/googleads/googleads-dotnet-lib/wiki/NoClientLibrary#adwords-api-create-a-campaign) and [reports](https://github.com/googleads/googleads-dotnet-lib/wiki/NoClientLibrary#downloading-adwords-api-reports) and [Google Ad Manager API services](https://github.com/googleads/googleads-dotnet-lib/wiki/NoClientLibrary#dfp-api-get-all-users).

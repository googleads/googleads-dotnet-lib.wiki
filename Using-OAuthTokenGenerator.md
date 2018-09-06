# Introduction

`OAuthTokenGenerator` is a Windows application that is distributed with Ads API .NET libraries. It allows you to generate a refresh token when you [access API using your own credentials (installed application flow)]( /googleads/googleads-dotnet-lib/wiki/API-access-using-own-credentials-(installed-application-flow)).

To get this application, download the [latest](/googleads/googleads-dotnet-lib/releases/latest) binary distribution of the client library, and look within `\lib` folder of the zipped file.

# Create an OAuth2 client ID

Follow the steps for the product you're using to generate a client ID and secret, then come back to this page.
- [AdWords](https://developers.google.com/adwords/api/docs/guides/authentication#2_create_a_client_id_and_client_secret)

# Generate a refresh token

Start OAuthTokenGenerator.exe. The welcome screen is as follows:

![Welcome screen](images/oauth2tokengenerator/image03.png)

You need to provide the client id and secret you obtained from the above step. You also need to choose the APIs that your application plans to use. Tick all that apply. Now click OK.

> **Note**: If you are working with Location Extensions in AdWords API and need to populate the [OAuthInfo field](https://developers.google.com/adwords/api/docs/reference/latest/FeedService.PlacesLocationFeedData#oAuthInfo) of `PlacesLocationFeedData`, then select the 'AdWords API' Scope on this screen.

This will bring up a login screen. Login with your Google account credentials.

![Login screen](images/oauth2tokengenerator/image01.png)

Once you sign in, you will be presented with a Consent screen:

![Consent screen](images/oauth2tokengenerator/image00.png)

Click the *Accept* button to accept the request. `OAuthTokenGenerator` will complete the flow and present another screen with the necessary configuration.

![Final configuration](images/oauth2tokengenerator/image02.png)

You need to copy this configuration to your App’s `App.config / Web.config`.
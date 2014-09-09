#Introduction

`OAuth2TokenGenerator` is a Windows application that is distributed with Ads API .NET libraries. It allows you to generate a refresh token when you use a Native application flow while implementing OAuth2 protocol for your application.

To get this application, download the [latest](/googleads/googleads-dotnet-lib/releases/latest) binary distribution of the client library, and look within `\lib` folder of the zipped file.

#Create an OAuth2 client ID

Follow the instructions in this [wiki article](How-to-create-OAuth2-client-id-and-secret) to create a project on the Google Developers Console, and create an OAuth2 client ID for a native application.

#Generate a refresh token

Start OAuth2TokenGenerator.exe. The welcome screen is as follows:

![Welcome screen](images/oauth2tokengenerator/image03.png)

You need to provide the client id and secret you obtained from the above step. You also need to choose the APIs that your application plans to use. Tick all that apply. Now click OK. This will bring up a login screen. Login with your Google account credentials.

![Login screen](images/oauth2tokengenerator/image01.png)

Once you sign in, you will be presented with a Consent screen:

![Consent screen](images/oauth2tokengenerator/image00.png)

Click the *Accept* button to accept the request. `OAuth2TokenGenerator` will complete the flow and present another screen with the necessary configuration.

![Final configuration](images/oauth2tokengenerator/image02.png)

You need to copy this configuration to your App’s `App.config / Web.config`.
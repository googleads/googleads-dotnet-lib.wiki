#Introduction

`OAuth2TokenGenerator` is a Windows application that is distributed with Ads API .NET libraries. It allows you to generate a refresh token when you use a Native application flow while implementing OAuth2 protocol for your application.

To get this application, download the binary distribution of the client library, and look within `\lib` folder of the zipped file. The latest binary distribution are available from the following locations:

- AdWords & AdxBuyer API .NET library: https://github.com/googleads/googleads-adwords-dotnet-lib/releases/latest
- DFP API .NET library: https://github.com/googleads/googleads-dfp-dotnet-lib/releases/latest
- DFA API .NET library: https://github.com/googleads/googleads-dfa-dotnet-lib/releases/latest 

#Getting an OAuth2 client id and secret

Follow the instructions in [this wiki article](./How-to-create-OAuth2-client-id-and-secret) to create a project on Google Cloud Console, and register an OAuth2 native application.

#Generating a refresh token

Start `OAuth2TokenGenerator.exe`. The welcome screen looks like follows:

![Welcome screen](images/oauth2tokengenerator/01_WelcomeScreen.png)

You need to provide the client id and secret you obtained from the above step. You also need to choose the APIs that your application plans to use. Tick all that apply. Now click OK.

This will bring up a login screen, as shown below. Login with your Google account credentials.

![Login screen](images/oauth2tokengenerator/02_Login.png)

Once you sign in, you will be presented with a Consent screen as shown below:

![Consent screen](images/oauth2tokengenerator/03_Consent.png)

Click **Accept** button to accept the request. `OAuth2TokenGenerator` will complete the flow and present another screen with the necessary configuration.

![Valid configuration](images/oauth2tokengenerator/04_Configuration.png)

You need to copy this configuration to your App’s `App.config / Web.config`.

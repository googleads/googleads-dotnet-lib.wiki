This guide will walk you through how to setup OAuth2 for API access using your own credentials using [server to server flow](https://developers.google.com/identity/protocols/OAuth2#serviceaccount). These steps only need to be done once, unless you revoke or delete your OAuth2 credentials.

### Step 1 - Creating OAuth2 credentials

Follow the steps for the product you're using to generate a **service account ID and a *.JSON file**, then come back to this page.

> If you're an AdWords user, please note that this flow requires a [Google Apps Domain](https://apps.google.com).

* [AdWords](https://developers.google.com/adwords/api/docs/guides/authentication#setting_up_service_account_access)
* [DFP](https://developers.google.com/doubleclick-publishers/docs/authentication#service)

### Step 2 - Setting up the client library using JSON configuration file

Configure the following keys in your `App.config / Web.config`.

```XML
<add key="OAuth2Mode" value="SERVICE_ACCOUNT" />
<add key="OAuth2ServiceAccountEmail" value="INSERT_OAUTH2_SERVICE_ACCOUNT_EMAIL_HERE" />
<add key="OAuth2SecretsJsonPath" value="INSERT_OAUTH2_SECRETS_JSON_FILE_PATH_HERE" />
```

### [Deprecated] Setting up the client library using certificate file

When creating a service account, it is also possible to generate a certificate (*.p12) file instead of a JSON file. This approach has been deprecated in favor of `OAuth2SecretsJsonPath` setting described above. The following documentation is provided for reference of users who are currently using *.p12 file. New users should use `OAuth2SecretsJsonPath` setting instead.

To use the JWT certificate (*.p12) to do service account flow, configure the following keys in your `App.config / Web.config`.

```XML
<add key="OAuth2Mode" value="SERVICE_ACCOUNT" />
<add key="OAuth2ServiceAccountEmail" value="INSERT_OAUTH2_SERVICE_ACCOUNT_EMAIL_HERE" />
<add key="OAuth2PrnEmail" value="INSERT_OAUTH2_USER_EMAIL_HERE" />
<add key="OAuth2JwtCertificatePath" value="INSERT_OAUTH2_JWT_CERTIFICATE_PATH_HERE" />
<add key="OAuth2JwtCertificatePassword" value="INSERT_OAUTH2_JWT_CERTIFICATE_PASSWORD_HERE" />
```

The default certificate password is `notasecret`.
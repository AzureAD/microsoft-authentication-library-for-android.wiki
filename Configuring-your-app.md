# Configure your MSAL.Android app

## Introduction

MSAL.Android is highly extensible and allows developers to customize several factors that can change the end user experience, app performance, geographies, and several other fields. To get started configuring your app, you'll want to become familiar with the MSAL configuration object.  We'll walk through how this works and how the different knobs your app can turn. 

## Basics

### 1. Create your configuration 

   The configuration object is JSON and lives in a file alongside your app. Feel free to drop it anywhere in your app, but we recommend creating your custom configuration in `res/raw/auth_config.json`.

### 2. Tell MSAL where to look

   Next, you need to tell MSAL where to look for your configuration. This is done in the instantiation of `PublicClientApplication`, for example:

   ```java
   sampleApp = new PublicClientApplication(this.getApplicationContext(), R.raw.auth_config);
   ```

### 3. Define your custom configuration

   In the configuration, there are some fields that are required and others that are optional. If you don't specify something that's optional, the library likely has a default or will use the data provided somewhere else to complete your app's configuration profile.

   Here's an example configuration with just the essentials that targets all Azure AD and Microsoft Account users:

   ```json
   {
     "client_id" : "<CLIENT_ID_FROM_https://apps.dev.microsoft.com>",
     "authorization_user_agent" : "DEFAULT",
     "redirect_uri" : "<CLIENT_ID_FROM_https://apps.dev.microsoft.com>://auth",
     "authorities" : [
       {
         "type": "AAD",
         "audience": {
          "type": "AzureADandPersonalMicrosoftAccount"
         }
       }
     ]
   }
   ```
## Configuration Properties

### General 
| Property        | Data Type  | Required | Notes |
| ------------- |-------------|-------------|-------------|
| client_id      | String | Yes | Your apps Client ID from https://apps.dev.microsoft.com |
| redirect_uri   | String | Yes | Your apps Redirect URI from https://apps.dev.microsoft.com |
| authorities | List\<Authority> | No | The list of authorities your app needs |
| authorization_user_agent | AuthorizationAgent (enum) | No | Read more in the SSO wiki article, Options: DEFAULT, BROWSER, WEBVIEW |
| http | HttpConfiguration | No | HTTP configurations like timeout |
| logging | LoggingConfiguration | No | Level of detail logger captures, Optional configs: pii_enabled (boolean), log_level ([values](https://github.com/AzureAD/microsoft-authentication-library-for-android/blob/dev/msal/src/main/java/com/microsoft/identity/client/Logger.java#L81)) |
| token_expiration_buffer | int | No | Time-to-expiration when MSAL will refresh your access token | 

### Authority Properties

| Property        | Data Type  | Required | Notes |
| ------------- |-------------|-------------|-------------|
| type      | String | Yes | Mirrors the audience or account type your app targets, Options: AAD, B2C |
| audience   | Object | No | Only applies to type=AAD, specifies the identity your app targets, mirror your app registration configuration|
| authority_url | String | Yes | Required if and only if type=B2C, indicates the authority url or policy your app should use  |
| default | boolean | Yes | If one or more authority is specified, a single default=true is required.  |

### Audience Properties
| Property        | Data Type  | Required | Notes |
| ------------- |-------------|-------------|-------------|
| type      | String | Yes | Indicates the audience your app wants to target, Options: AzureADandPersonalMicrosoftAccount, PersonalMicrosoftAccount, AzureADMultipleOrgs, or AzureADMyOrg |
| tenant_id   | String | Yes | Required if and only if type=AzureADMyOrg. Optional for other type values. This can be a tenant domain (e.g. contoso.com) or a tenant ID (e.g. 72f988bf-86f1-41af-91ab-2d7cd011db46)|
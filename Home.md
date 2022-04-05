The Microsoft Authentication Library (MSAL) for Android is an Auth SDK that can be used to seamlessly integrate authentication into your Android app and give access to the entire Microsoft ecosystem. 

This platform allows you to easily target several identities including Azure AD (Work and School accounts), Microsoft Accounts (Outlook.com, hotmail.com, and several others), or Azure AD B2C (Social and Local accounts). 
Your app will then have access to the entire set of Microsoft cloud APIs including the Microsoft Graph, Office 365, Azure, and any API you want to protect.  

The wiki is intended to document common patterns, error handling & debugging best practices, extra library functionality (e.g. logging, telemetry), and any active bugs or common issues with known mitigations. If you're looking for more help getting started with Azure AD, Microsoft Accounts, or Azure AD B2C, check out the full [Microsoft identity platform docs](https://aka.ms/aaddev). If you're looking for more info about the Microsoft Graph API, check out the [Microsoft Graph docs](https://graph.microsoft.io).

If there are specific pieces of content you'd like to see or errors your app has encountered, create a [Github issue](https://github.com/AzureAD/microsoft-authentication-library-for-android/issues) letting us know! 

## MSAL Android Documentation 

### Getting started with MSAL
- [Register your app](https://docs.microsoft.com/azure/active-directory/develop/quickstart-register-app)
- [Quickstart](https://docs.microsoft.com/azure/active-directory/develop/quickstart-v2-android)
- [Tutorial](https://docs.microsoft.com/azure/active-directory/develop/tutorial-v2-android)
- [MSAL Code Samples](MSAL-Code-Samples)
- [Configuring your app](https://docs.microsoft.com/azure/active-directory/develop/msal-configuration)

### Migrating
- [ADAL to MSAL for Android](https://docs.microsoft.com/azure/active-directory/develop/migrate-android-adal-msal)
- [MSAL 0.3.2 to MSAL 1.0.0](MSAL-migration-guide-0.3.2-1.0.0) 
- [Migrate to Using TokenParameters Subclasses](TokenParameters-subclasses-migration)

### Advanced Features
- [SSO with custom Browsers & WebViews](https://docs.microsoft.com/azure/active-directory/develop/authorization-agents)
- [B2C Accounts](https://docs.microsoft.com/azure/active-directory/develop/msal-android-b2c)
- [IAccounts and access to claims](https://docs.microsoft.com/azure/active-directory/develop/accounts-overview)
- [Brokered Auth](https://docs.microsoft.com/azure/active-directory/develop/brokered-auth)
- [Single and Multi Account Mode](https://docs.microsoft.com/azure/active-directory/develop/single-multi-account)
- [Logging](https://docs.microsoft.com/en-us/azure/active-directory/develop/msal-logging-android)
- [Global Settings](Global-settings-guide)

### Help and Contributing
- [Error Handling in MSAL-Android](https://docs.microsoft.com/en-us/azure/active-directory/develop/msal-android-handling-exceptions)
- [MSAL questions, bugs, and issues](MSAL-questions,-bugs,-and-issues)
- [Redirect URI, `IntentFilter` Troubleshooting](https://github.com/AzureAD/microsoft-authentication-library-for-android/wiki/Troubleshooting-Redirect-URI,-IntentFilter-Issues)
- [FAQ](MSAL-FAQ)
- [Contributing](MSAL-Contributing)
- [Learn More](https://docs.microsoft.com/azure/active-directory/develop/v2-overview)
- [General Auth help](https://docs.microsoft.com/azure/active-directory/develop/developer-support-help-options)
- [Troubleshooting SSL Certificate Issues with ADFS](https://github.com/AzureAD/azure-activedirectory-library-for-android/wiki/SSL-Certificate-Validation-with-ADFS)

### News
- [Releases](https://github.com/AzureAD/microsoft-authentication-library-for-android/releases)
- [Roadmap](Roadmap)

### Other resources
- [Javadocs](http://javadoc.io/doc/com.microsoft.identity.client/msal/)
- [Other Code Samples](https://github.com/azure-samples?utf8=%E2%9C%93&q=android+v2&type=&language=)
- [Azure AD Developer guide](https://aka.ms/aaddev)
- [Other Auth libraries](https://docs.microsoft.com/en-us/azure/active-directory/develop/reference-v2-libraries)




# Global Settings

Currently, developers configure their MSAL application by populating a JSON file and pass that file in when creating a `PublicClientApplication` instance (refer to https://docs.microsoft.com/en-us/azure/active-directory/develop/msal-configuration).

We've created a new `GlobalSettings` class, which allows developers to pass in a global configuration JSON file before creating any `PublicClientApplication` instances. This global config file is structured exactly the same as the current configuration files, but once initialized through the `GlobalSettings` class, any configuration fields included in the file (let's call them "global fields") will be applied to all subsequent `PublicClientApplication` instances created. `PublicClientApplication` instances still have their own configuration files (AKA PCA-specific config file) to specify any fields that the global file does not set. If both the global file and the PCA-specific file define a particular field, the global definition is given priority.

# 


# Exceptions

Developers are permitted to create their `PublicClientApplication` instance without initializing the global settings, but the library will send a warning through the logger that this was done.

If global settings have already been initialized, trying to initialize them again will cause an `MsalClientException` to be thrown.

If a PCA object has already been created by the developer, trying to initialize global settings will cause an `MsalClientException` to be thrown.
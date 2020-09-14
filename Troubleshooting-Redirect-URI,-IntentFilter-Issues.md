## View your assembled app's redirect URI configuration
To help you create (or troubleshoot) your app registration, we have added a helper function to `PublicClientApplication`, to help you configure and diagnose issues with your redirect URI, as well as redirect `Activity`.

Starting with MSAL 2.0.0, you can invoke the following method to output your application's suggested configuration.
```java
// From any Activity in your app, call this static method
PublicClientApplication.showExpectedMsalRedirectUriInfo(MyActivity.this);
```

![](https://user-images.githubusercontent.com/8864677/88484771-e9b64e80-cf25-11ea-98d1-d7876ff8028c.png)

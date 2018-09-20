## Get started
To get started using MSAL, this article gives a brief overview of the library pattern with simple code samples. While these are functional, it's recommended to use one of the more complete code samples later on in the Wiki or official documentation for real applications. 

To learn more about Microsoft identity platform, checkout the [Microsoft identity platform guide](https://aka.ms/aaddev).  

### 1. Get the project

In the build.gradle,

```gradle 
    repositories {
        mavenCentral()
    }
    dependencies {
        compile('com.microsoft.identity.client:msal:0.1.+') {
            // if your app includes android support
            // libraries or GSON in its dependencies
            // uncomment below

            // exclude group: 'com.android.support', module: 'appcompat-v7'
            // exclude group: 'com.google.code.gson'
        }
    }
```
### 2. Update the Android Manifest

In AndroidManifest.XML, 

1. Give your app Internet/Network permissions. 

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
```

2. Configure your Intent filter, make sure you add in your app's configurations.
```xml
    <!--Intent filter to capture System Browser calling back to our app after Sign In-->
    <activity
        android:name="com.microsoft.identity.client.BrowserTabActivity">
        <intent-filter>
            <action android:name="android.intent.action.VIEW" />
            <category android:name="android.intent.category.DEFAULT" />
            <category android:name="android.intent.category.BROWSABLE" />
            <data android:scheme="msal<YOUR_CLIENT_ID>"
                android:host="auth" />
        </intent-filter>
    </activity>
```

### 3. Initialize MSAL 

```java
    PublicClientApplication myApp = new PublicClientApplication(
                    this.getApplicationContext(),
                    CLIENT_ID);
```

### 4. Add an onActivityResult to handle Auth responses

```java
    /* Handles the redirect from the System Browser */
    @Override
    protected void onActivityResult(int requestCode, int resultCode, Intent data) {
        sampleApp.handleInteractiveRequestRedirect(requestCode, resultCode, data);
    }
```

### 5. Get tokens

There are two primary methods in MSAL, `acquireToken(...)` and `acquireTokenSilent(...)`. Both are used to get tokens, with the former being solely interactive (the user will see some a browser that may potentially ask them to enter their credentials to sign in again) while the latter will always be silent.  

In the code below, we'll get tokens for the `User.Read` scope of the Microsoft Graph API. 

#### Interactive Request

```java
myApp.acquireToken(this, "User.Read", getAuthInteractiveCallback());
```

And the required callback, 

```java
    private AuthenticationCallback getAuthInteractiveCallback() {
        return new AuthenticationCallback() {
            @Override
            public void onSuccess(AuthenticationResult authenticationResult) {
                /* Successfully got a token, use it to call a protected resource */

                String accessToken = authenticationResult.getAccessToken();
            }
            @Override
            public void onError(MsalException exception) { 
                /* Failed to acquireToken */

                if (exception instanceof MsalClientException) {
                    /* Exception inside MSAL, more info inside MsalError.java */
                } else if (exception instanceof MsalServiceException) {
                    /* Exception when communicating with the STS, likely config issue */
                }
            }
            @Override
            public void onCancel() {
                /* User canceled the authentication */
            }
        };
    }
```

#### Silent Request

Note: You'll want to check if the `getUser()` request has actual users before supplying it to `acquireTokenSilent(...)`. 

```java
 sampleApp.acquireTokenSilentAsync(SCOPES, myApp.getUsers().get(0), getAuthSilentCallback());
```

```java
    private AuthenticationCallback getAuthSilentCallback() {
        return new AuthenticationCallback() {
            @Override
            public void onSuccess(AuthenticationResult authenticationResult) {
                /* Successfully got a token, call your API now */
                Log.d(TAG, "Successfully authenticated");
            }

            @Override
            public void onError(MsalException exception) {
                /* Failed to acquireToken */
                Log.d(TAG, "Authentication failed: " + exception.toString());

                if (exception instanceof MsalClientException) {
                    /* Exception inside MSAL, more info inside MsalError.java */
                } else if (exception instanceof MsalServiceException) {
                    /* Exception when communicating with the Auth service */
                } else if (exception instanceof MsalUiRequiredException) {
                    /* Tokens expired or no session, retry with interactive */
                }
            }

            @Override
            public void onCancel() {
                /* User canceled the authentication */
                Log.d(TAG, "User cancelled login.");
            }
        };
    }
```
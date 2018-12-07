# MSAL Authorization Flow for Android
When using the MSAL in your Android application, you can choose between browser or webView to launch the login flow.

![login_ux_msal](https://user-images.githubusercontent.com/16140683/49622087-f36bf680-f97c-11e8-9498-4b481100476e.jpg)


For applications using browser based login flow, the user can achieve SSO and reduce the number of times the user has to type in the credentials. If the application uses MSAL with webView and without Authenticator or Company Portal app, the users will have to enter their credentials for each application.

If the application uses MSAL with broker, then the users can achieve SSO across application through the broker apps, Microsoft Authenticator and Company Portal app. The user can get the support of MAM, MDM, CBA for 1st party applications with current market release broker apps.

## Sign in with webView
The dev can choose to use the native webView by passing 
```json
"authorization_user_agent" : "WEBVIEW"
```
 in the configuration JSON file. By using the native webView, the user signs in directly into the app. And the tokens will be kept inside the sandbox of the app. As a result, the user cannot get the SSO across applications without the broker app.

## Sign in with Default Browser
MSAL is using the browser as default and the dev can choose to use browser by passing 
```json
"authorization_user_agent" : "BROWSER"
```
 in the configuration JSON file. MSAL user could achieve SSO with device browser because of the shared jar coockie of browser app.

Based on the diversity nature of the Android manufactures, it is impossible for MSAL to specify a browser package across different Android phone. Thus, MSAL is calling `com.microsoft.identity.common.internal.ui.browser.BrowserSelector.select(final Context context)` to select the browser to launch the sign in page.  

To select one browser, MSAL retrieves the full list of browsers installed on the device by calling `com.microsoft.identity.common.internal.ui.browser.BrowserSelector.getAllBrowsers(final Context context)`. The list is in the order returned by the package manager, so indirectly reflects the user's preferences. i.e. the default browser, if set, should be the first entry in the list. The _first_ browser in the list will be selected no matter weather or not the custom tabs supported.

If there is no browser packages returned by `BrowserSelector.getAllBrowsers()`, MSAL will fallback to use the native webView to launch the sign in page.

>Note on the consistency of `BrowserSelector.select()`'s return. The order of browsers list is from best to worst and decided by resolveActivity(Intent, int). This means if the device default setting is not changed, same browser should be launched next time.

If the browser is selected by `BrowserSelector.select()`, MSAL will check if customTabs is supported by this browser. If so, MSAL will open the browser custom tab to do the login. If not, MSAL will launch this browser externally and loading the login url.

> Note that MSAL will not necessarily launch Chrome if other browser is set as default. For example, on the Samsung S7 which has both Samsung Browser and Chrome installed, Samsung Browser is set as the default browser. MSAL will launch package `com.sec.android.app.sbrowser` and finish the sign-in flow.

In addition, with the MSAL technical requirement on custom schema, there is a certain number of browsers does not support MSAL authorization flow at all. This will be supported with the blocked list feature in the upcoming release.

Here is a matrix we've tested on different manufactures and browsers.

|                | Built-in Browser | Chrome | Opera  | Edge | UC Browser | Firefox |
| ------------- |:-------------:| -----:|-----:|-----:|-----:|-----:|
| Nexus 4 (API 17) | pass | pass |not applicable |not applicable |not applicable |not applicable |
| Samsung S7 (API 25 ) | pass* | pass | pass | pass | fail |pass |
| Huawei (API 26) |pass** | pass | fail | pass | pass |pass |
| Vivo (API 26) |pass|pass|pass|pass|pass|fail|
| Pixel 2 (API 26) |pass | pass | pass | pass | fail |pass |
| Oppo | pass | not applicable*** |not applicable  |not applicable |not applicable | not applicable|
| OnePlus (API 25 )|pass | pass | pass | pass | fail |pass |
| Nexus (API 28)|pass | pass | pass | pass | fail |pass |
|MI| pass | pass | pass | pass | fail |pass |


*Samsung's built-in browser is Samsung Internet.

**Huawei's built-in browser is Huawei Browser.

***The default browser cannot be changed inside the Oppo device setting.
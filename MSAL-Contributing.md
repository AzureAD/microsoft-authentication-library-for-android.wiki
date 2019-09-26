## Contribute

We enthusiastically welcome contributions and feedback. You should clone the repo and start contributing now.

This project has adopted the [Microsoft Open Source Code of Conduct](https://opensource.microsoft.com/codeofconduct/). For more information see the [Code of Conduct FAQ](https://opensource.microsoft.com/codeofconduct/faq/) or contact [opencode@microsoft.com](mailto:opencode@microsoft.com) with any additional questions or comments. 

To build MSAL for android, follow the steps bellow.

### Clone

MSAL uses a submodule for a "common" library shared by MSAL, ADAL and the Microsoft authentication library.

```cmd
git clone --recurse-submodules https://github.com/AzureAD/microsoft-authentication-library-for-android.git
cd msal
git submodule init
git submodule update
```

### MSAL Flavors

```gradle
 flavorDimensions "main"

productFlavors {
    // The 'local' productFlavor sources common from mavenLocal and is intended to be used
    // during development.
    local {
        dimension "main"
        versionNameSuffix "-local"
    }

    // Intended for nightly builds
    snapshot {
        dimension "main"
    }

    // The 'dist' productFlavor sources common from a central repository and is intended
    // to be used for releases.
    dist {
        dimension "main"
    }
}
```

### Build

```cmd
.\gradlew assembleLocalDebug
```

### Run Tests

>NOTE: This requires a connected device (physical device or Android Emulator)

```cmd
.\gradlew connectedLocalDebugAndroidTest
```

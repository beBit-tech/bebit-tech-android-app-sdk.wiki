
## Step 1 - Install OmniSegment

##### Add the OmniSegment library to your project

##### Java Project

In your project's build.gradle file:

```gradle
allprojects {
    repositories {
        // Other repositories
        maven { url 'https://jitpack.io' }
    }
}

dependencies {
    // Other dependencies
    implementation 'androidx.appcompat:appcompat:1.6.1'
    implementation 'com.google.android.material:material:1.11.0'
    implementation 'com.google.android.gms:play-services-ads-identifier:18.0.1'
    implementation 'androidx.lifecycle:lifecycle-runtime:2.7.0'

    // After 1.0.7 SDK version
    implementation 'androidx.webkit:webkit:1.16.0'
    implementation 'androidx.lifecycle:lifecycle-process:2.7.0'

    implementation 'com.github.beBit-tech:bebit-tech-android-app-sdk:$VERSION@aar'
}
```

##### Kotlin Project

In your project's setting.gradle file:

```gradle
dependencyResolutionManagement {
    repositories {
        // Other repositories
        maven { url = uri("https://jitpack.io") }
    }
}
```

In your app's build.gradle file:

```gradle
dependencies {
    // Other dependencies
    implementation("androidx.appcompat:appcompat:1.6.1")
    implementation("com.google.android.material:material:1.11.0")
    implementation("com.google.android.gms:play-services-ads-identifier:18.0.1")
    implementation("androidx.lifecycle:lifecycle-runtime:2.7.0")

    // After 1.0.7 SDK version
    implementation("androidx.webkit:webkit:1.16.0")
    implementation("androidx.lifecycle:lifecycle-process:2.7.0")

    implementation("com.github.beBit-tech:bebit-tech-android-app-sdk:$VERSION@aar")
}
```

> From SDK 1.0.7, the SDK needs `androidx.webkit:webkit:1.16.0`. Without it, the app crashes when `OmniSegment.initialize` runs. `androidx.webkit` 1.16.0 depends on `kotlin-stdlib` 2.1, so an app that compiles Kotlin code needs Kotlin Gradle plugin 2.0 or later.

> Remember replace $VERSION with the version you want to use, and sync your project after making these changes.

#### Permissions

The OmniSegment library requires the following permissions:

##### INTERNET

```xml
<uses-permission android:name="android.permission.INTERNET"/>
```

## Step 2 - Initialize OmniSegment

To import and initialize the OmniSegment library, call the following code in the `onCreate()` method of your application class:

```java
OmniSegment.initialize(this, "API_KEY", "TID");
```

Note: If you do not currently have a custom application implemented, you will need to create one. A custom application should have the following structure:

```java
public class CustomApplication extends Application {
    @Override public void onCreate() {
        super.onCreate();
        OmniSegment.initialize(this, "API_KEY", "TID");
   }
}
```

Call `OmniSegment.initialize` immediately after `super.onCreate()`, and before any call to `OmniSegment.trackEvent`, `OmniSegment.login`, or `OmniSegment.logout`. A call to these methods before `OmniSegment.initialize` fails, because the SDK has not created its event storage yet.

You’ll need to update your manifest to use your application:

```xml
<application
    android:name=".CustomApplication">
</application>
```
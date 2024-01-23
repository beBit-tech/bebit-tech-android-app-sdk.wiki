


## Step 1 - Install OmniSegment

> 待研究後補充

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

You’ll need to update your manifest to use your application:

```xml
<application
    android:name=".CustomApplication">
</application>
```
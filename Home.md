##  Android SDK Integration Guide
> [!IMPORTANT]
> Android SDK now has a minimum supported version of Android 7, but Android 10 and above (including 10) are required to properly display popups.



This guide explains where and when each method should be used, along with a sequence diagram that visualizes the overall flow.



### 1. Debug Logs and SDK Initialization

- **[Enable debug logs](https://github.com/beBit-tech/bebit-tech-android-app-sdk/wiki/Usage#enable-debug-logs)**  
  - **When:** Before calling `OmniSegment.initialize`  
  - **Purpose:** Helps during development and debugging by logging the SDK's internal processes and the payloads being sent.
  ```java
  OmniSegment.enableDebugLogs(true);
  ```

- **[Initialize SDK](https://github.com/beBit-tech/bebit-tech-android-app-sdk/wiki/Installation#step-2---initialize-omnisegment)**  
  - **When:** After enabling debug logs, in your Application class's `onCreate` method  
  - **Purpose:** Sets up the SDK with your API key and Android TID.
  ```java
  OmniSegment.initialize(this, "YOUR_API_KEY", "YOUR_ANDROID_TID");
  ```


### 2. Override Default App and Device Information

- **[setAppId, setAppVersion, setAppName, setDeviceId](https://github.com/beBit-tech/bebit-tech-android-app-sdk/wiki/Track-events#track-events)**  
  - **When:** After initialization and before any `trackEvent` calls  
  - **Purpose:** Override the default values (such as App ID, Version, App Name, and Device ID) with your own values.
  ```java
  OmniSegment.setAppId("your.app.id");
  OmniSegment.setAppVersion("1.0.0");
  OmniSegment.setAppName("YourAppName");
  OmniSegment.setDeviceId("your-device-id");
  ```

- **[Set Firebase Cloud Messaging (FCM) Token](https://github.com/beBit-tech/bebit-tech-android-app-sdk/wiki/Usage#set-firebase-cloud-messaging-token)**  
  - **When:** After SDK initialization, when you receive the FCM token  
  - **Purpose:** Provides the FCM token to the SDK for push notifications.
  ```java
  OmniSegment.setFCMToken("your-fcm-token");
  ```

- **[Workflow triggered app popup](https://github.com/beBit-tech/bebit-tech-android-app-sdk/wiki/Workflow-triggered-app-popup-setup)** 
  - **When:** When your app receives a push notification that contains OmniSegment data
  - **Purpose:** Processes OmniSegment-specific notification data for popups via Workflow triggered
  ```java
  // In your FirebaseMessagingService implementation:
  OmniSegment.handleNotification(remoteMessage.getData());
  ```


### 3. User Identity Management

- **[LOGIN and LOGOUT](https://github.com/beBit-tech/bebit-tech-android-app-sdk/wiki/Usage#set-user)**  
  - **When:** On user interaction (e.g., when the login/logout button is tapped)  
  - **Purpose:**  
    - **LOGIN:** Call when the user logs in to track the login event and set the user ID.
    ```java
    OmniSegment.login("user_uid");
    ```
    - **LOGOUT:** Call when the user logs out to track the logout event and clear the user ID.
    ```java
    OmniSegment.logout();
    ```

- **[SET UID and CLEAR UID](https://github.com/beBit-tech/bebit-tech-android-app-sdk/wiki/Usage#set-user)**  
  - **When:** Before tracking events, depending on the user's login state  
  - **Purpose:**  
    - **SET UID:** Ensures that events include the user ID when the user is logged in.
    ```java
    OmniSegment.setUid("user_uid");
    ```
    - **CLEAR UID:** Ensures that events do not include the user ID when the user is logged out.
    ```java
    OmniSegment.clearUid();
    ```


### 4. WebView Management

If your app includes a WebView and you need to track events within it:

- **[Managing WebView Location](https://github.com/beBit-tech/bebit-tech-android-app-sdk/wiki/Usage#managing-webview-document-location)**  
  - **When:** In apps that contain a WebView  
  - **Purpose:** Allows you to override the default document location in WebView events or reset it back to default.
  ```java
  OmniSegment.setWebViewLocation("custom_location");
  OmniSegment.resetWebViewLocation();
  ```

- **[Integrating OmniSegment SDK with WebView Pages in Android](https://github.com/beBit-tech/bebit-tech-android-app-sdk/wiki/Usage#integrating-omnisegment-sdk-with-webview-pages-in-android)** 
  - **When:** When configuring your WebView  
  - **Purpose:** To include the OmniSegment JavaScript interface in your WebView for proper event tracking.
  ```java
  WebView webView = findViewById(R.id.webview);
  OmniSegment.addOmniSegmentJavascriptInterface(webView);
  ```


### 5. Popup and Current Page Management

- **[Set Popup Redirect Callback](https://github.com/beBit-tech/bebit-tech-android-app-sdk/wiki/Usage#setting-up-popup-redirect-callbacks)**  
  - **When:** When your popup requires a custom URL redirection  
  - **Purpose:** Allows you to define a callback function to handle the redirection behavior.
  ```java
  OmniSegment.setPopupRedirectCallback(url -> {
      // Custom handling of URL redirection
      // For example, opening in your custom WebView
      myWebView.loadUrl(url);
  });
  ```

- **[Set Current Page](https://github.com/beBit-tech/bebit-tech-android-app-sdk/wiki/Usage#set-current-page)**  
  - **When:** Every time a user navigates to a new page or screen  
  - **Purpose:** Updates the current page context so that popups know the current page name.
  ```java
  OmniSegment.setCurrentPage("HomePage");
  ```


### 6. [App Banner Integration](https://github.com/beBit-tech/bebit-tech-android-app-sdk/wiki/App-Banner)

- **When:** When the host application needs to request and render a native App Banner placement.
- **Purpose:** Requests eligible data-only content. The host application owns rendering and reports the actual display, click, and close lifecycle through the returned delivery object.


### 7. [Event Tracking](https://github.com/beBit-tech/bebit-tech-android-app-sdk/wiki/Track-events#track-event)

- **When:** After all the above configurations are completed  
- **Purpose:** To send tracked events (using built-in or custom events) to the OmniSegment server.
```java
// Using built-in events
OmniSegment.trackEvent(OSGEvent.appOpen());
OmniSegment.trackEvent(OSGEvent.search(searchParams));

// Using custom events
OSGEvent customEvent = OSGEvent.custom("custom_action", "value");
customEvent.appendAttribute("key", "value");
OmniSegment.trackEvent(customEvent);
```



### Sequence Diagram

Below is a Mermaid sequence diagram that visualizes the overall flow:

```mermaid
sequenceDiagram
    participant Dev as Developer/App
    participant SDK as OmniSegment SDK
    participant Web as WebView

    %% Step 1: Debug and Initialization
    Dev->>SDK: enableDebugLogs(true)
    Dev->>SDK: initialize(applicationContext, "YOUR_API_KEY", "YOUR_ANDROID_TID")
    
    %% Step 2: Set App/Device Info & FCM Token
    Dev->>SDK: setAppId("your.app.id")
    Dev->>SDK: setAppVersion("1.0.0")
    Dev->>SDK: setAppName("YourAppName")
    Dev->>SDK: setDeviceId("your-device-id")
    Dev->>SDK: setFCMToken("your-fcm-token")
    Note right of SDK: (SDK will automatically track appOpen())
    
    %% Step 3: User Identity Management
    alt User logs in
        Dev->>SDK: login(uid:"user_uid")
        Note right of SDK: uid is set for tracking
    else User is not logged in
        Dev->>SDK: clearUid()
    end
    
    %% Step 4: Popup and Page Management
    Dev->>SDK: setCurrentPage("HomePage")
    Dev->>SDK: setPopupRedirectCallback(url -> { /* handle redirect */ })
    
    %% Step 5: WebView Management (if applicable)
    Dev->>Web: Configure WebView
    Dev->>SDK: addOmniSegmentJavascriptInterface(webView)
    Web->>SDK: setWebViewLocation("custom_location")
    Web->>SDK: resetWebViewLocation() 
    
    %% Step 6: App Banner (if applicable)
    Dev->>SDK: requestBannerContent(pageKey, bannerKey)
    SDK-->>Dev: CONTENT / NO_CONTENT / FAILED
    Dev->>SDK: reportDisplayed / reportClicked / reportClosed

    %% Step 7: Event Tracking
    Dev->>SDK: trackEvent(OSGEvent.search(...))
    
    %% Step 8: Handle Push Notifications
    Note over Dev,SDK: When push notification received
    Dev->>SDK: handleNotification(remoteMessage.getData())
```

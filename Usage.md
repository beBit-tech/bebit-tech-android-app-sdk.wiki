
## Set User

After the user logs in, you need to provide the user's uid to the sdk, so that the sdk can use it when sending records.

```java
OmniSegment.login("uid")
```

When the user logs out:

```java
OmniSegment.logout()
```

## Set Current Page

When the user enters a new page, you need to provide the page key to the sdk, so that the sdk can use it to determine whether to display a popup.

```java
OmniSegment.setCurrentPage("page_key")
```

## Set Firebase Cloud Messaging Token

> Note: Before using this feature, you need to integrate Firebase SDK into your project and enable GooFirebase services for your app.

You need to provide the user's Firebase Cloud Messaging Token to the sdk, so that the sdk can use it when sending records and push notifications.

```java
OmniSegment.setFCMToken("fcmToken")
```

<!-- ## Enable debug logs

To enable debug logs, add the following code to your application delegate (or scene delegate):

```swift
OmniSegment.enableDebugLogs()
``` -->
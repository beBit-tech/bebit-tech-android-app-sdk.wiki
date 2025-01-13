This guide explains how to use the app push mechanism to trigger app popups based on incoming push notification data from Firebase. The mechanism involves evaluating notification data to determine whether to display the message or suppress it.

## Workflow Overview

1. Notifications are received from Firebase through the app push mechanism.
2. Incoming data is processed using the OmniSegment.handleNotification method.
3. Based on the processed result, the app decides whether to display the message or suppress it.

## Setup

To handle incoming push notifications and trigger app popups, integrate the following code into your FirebaseMessagingService.

```java
public class MyFirebaseMessagingService extends FirebaseMessagingService {

  @Override
  public void onMessageReceived(RemoteMessage remoteMessage) {

    // check if this message should be displayed
    boolean shouldDisplay = OmniSegment.handleNotification(remoteMessage.getData());
    if (!shouldDisplay) {
    // if not just return this
      return;
    }

    // ... rest of your implementation of displaying message

```
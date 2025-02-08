## 1. FCM Payload Structure Received by the App

When a Firebase Cloud Messaging (FCM) push notification is received by the app, the payload format looks like this:
```json
{
    "to": "DEVICE_FCM_TOKEN",
    "notification": {
        "title": "New Notification",
        "body": "Check out this image!",
        "sound": "default"
    },
    "data": {
        "image_url": "https://example.com/sample-image.jpg"
    }
}
```

## 2. Handling image_url in the App to Display Image Notifications

Firebase SDK supports displaying images in push notifications. The app must specifically handle data.image_url to display an image in the notification.

Before testing, make sure you have already setup the image_url key/value in omnisegment app push template page.


1. Setup Required Dependencies
To load images dynamically, Glide must be added to your build.gradle:
```gradle
dependencies {
    implementation 'com.github.bumptech.glide:glide:4.12.0'
    annotationProcessor 'com.github.bumptech.glide:compiler:4.12.0'
}
```

2. Modify MyFirebaseMessagingService.java to Handle Images
```java
import android.graphics.Bitmap;
import android.graphics.drawable.Drawable;
import androidx.annotation.NonNull;
import androidx.annotation.Nullable;
import com.bumptech.glide.Glide;
import com.bumptech.glide.request.target.CustomTarget;
import com.bumptech.glide.request.transition.Transition;
```

```java
private void handleNotification(String title, String body, String destinationUrl, String response, String image_url) {
    String channelId = "default";
    Intent intent = new Intent(this, MainActivity.class);
    intent.addFlags(Intent.FLAG_ACTIVITY_CLEAR_TOP);
    PendingIntent pendingIntent = PendingIntent.getActivity(this, 0, intent, PendingIntent.FLAG_ONE_SHOT | PendingIntent.FLAG_IMMUTABLE);

    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
        NotificationChannel channel = new NotificationChannel(
                channelId,
                "Default Channel",
                NotificationManager.IMPORTANCE_HIGH);
        NotificationManager manager = getSystemService(NotificationManager.class);
        manager.createNotificationChannel(channel);
    }

    NotificationCompat.Builder builder = new NotificationCompat.Builder(this, channelId)
            .setSmallIcon(R.mipmap.ic_launcher)
            .setContentTitle(title)
            .setContentText(body)
            .setPriority(NotificationCompat.PRIORITY_HIGH)
            .setContentIntent(pendingIntent)
            .setAutoCancel(true);

    if (image_url != null && !image_url.isEmpty()) {
        Glide.with(this)
                .asBitmap()
                .load(image_url)
                .into(new CustomTarget<Bitmap>() {
                    @Override
                    public void onResourceReady(@NonNull Bitmap resource, Transition<? super Bitmap> transition) {
                        builder.setLargeIcon(resource);
                        builder.setStyle(new NotificationCompat.BigPictureStyle().bigPicture(resource));
                        NotificationManagerCompat.from(MyFirebaseMessagingService.this).notify(0, builder.build());
                    }
                    @Override
                    public void onLoadCleared(@Nullable Drawable placeholder) {}
                });
    } else {
        NotificationManagerCompat.from(this).notify(0, builder.build());
    }
}
```
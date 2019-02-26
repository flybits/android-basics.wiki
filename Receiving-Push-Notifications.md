[Getting relevant Content](https://github.com/flybits/android-basics/wiki/Getting-Content) from the Experience Studio is an important component of the Flybits platform, however, it is not by not means the only component. [Rules](https://github.com/flybits/android-basics/wiki/Creating-a-Context-Rule) not only dictate which Content should be displayed within your application, it also dictates when Push Notifications should be delivered to the mobile application based on changing Context values. Before implementing Push Notifications within your mobile application make sure you read the [Push Notification creation process](https://github.com/flybits/android-basics/wiki/Creating-Push-Notifications) through the Experience Studio.

The first step to enabling Flybits Push Notifications through code is to make sure that you have enabled the PushScope in the FlybitsManager class as indicated [here](https://github.com/flybits/android-basics/wiki/Connecting-To-Flybits). You have connected to Flybits without the PushScope and are adding it now please make sure that you disconnect first or perform a fresh install of the application after you have uninstalled it.

### Updating your build.gradle files
To your Project's build.gradle file make sure the following is added to your buildscript dependencies section.
```gradle
classpath 'com.google.gms:google-services:4.2.0' //Or Update to Latest Version
```

Add google-services plugin to the end of your Module's build.gradle class
```gradle
apply plugin: 'com.google.gms.google-services'
```

Finally make sure that module has a google-services.json that is retrieved from your [Firebase Project](https://console.firebase.google.com) that you created [here](https://github.com/flybits/android-basics/wiki/Enabling-Push-Notifications)

### Creating a FCM Push Receiver Service
Once you environment is set up with everything that you need for Firebase you need to create an Android Service class for retrieving Push Notification and displaying them to the end user. Below is an example of such a class.
```java
import android.app.NotificationChannel;
import android.app.NotificationManager;
import android.content.Context;
import android.os.Build;
import android.support.v4.app.NotificationCompat;
import android.util.Log;
import com.flybits.android.push.FlybitsNotificationManager;
import com.flybits.android.push.PushManager;
import com.flybits.android.push.exceptions.FlybitsPushException;
import com.flybits.android.push.models.Push;
import com.flybits.commons.library.api.results.callbacks.ObjectResultCallback;
import com.flybits.commons.library.exceptions.FlybitsException;
import com.flybits.samples.android.basics.R;
import com.google.firebase.messaging.FirebaseMessagingService;
import com.google.firebase.messaging.RemoteMessage;

import java.util.Map;

public class BasicsFCMReceiver extends FirebaseMessagingService {

    private static final String NOTIFICATION_CHANNEL_FLYBITS = "com.flybits.push.channel.generic";
    private static final String _TAG = "FCMReceiver";

    @Override
    public void onMessageReceived(final RemoteMessage message) {

        Log.d(_TAG, "FCM Message Received: " + message.getData().toString());

        final Map data = message.getData();
        /************************************************************************
         * SETUP: Step 1
         *
         * Parse the Push Notification and verify it is a Push Notification coming
         * from Flybits
         ***********************************************************************/
        PushManager.parsePushNotification(getBaseContext(), data, new ObjectResultCallback<Push>() {
            @Override
            public void onSuccess(Push push) {
                /************************************************************************
                 * Valid Flybits Push Notification
                 ***********************************************************************/
                displayPushSimple(getApplicationContext(), push);
            }

            @Override
            public void onException(FlybitsException e) {
                if (e instanceof FlybitsPushException) {
                    /************************************************************************
                     * SETUP: Optional Step
                     *
                     * This is not a Flybits Push Notification. It was probably caused by another
                     * Push service. This should be handled in whichever manner the other Push service
                     * in your application indicates within their documentation.
                     ***********************************************************************/
                }
            }
        });
    }

    /************************************************************************
     * Simple Push Display Through Flybits
     ***********************************************************************/
    private void displayPushSimple(Context context, Push push){

        FlybitsNotificationManager manager = new FlybitsNotificationManager.Simplifier(context, push, R.mipmap.ic_flybits_notification)
            //you may choose to have other options here.
            .build();

        manager.show();
    }

    /************************************************************************
     * Custom Push Display
     ***********************************************************************/
    private void displayPush(Push push) {
        NotificationManager mNotificationManager = (NotificationManager) getSystemService(Context.NOTIFICATION_SERVICE);

        long[] vibration = new long[1];
        vibration[0] = 100L;

        NotificationCompat.BigTextStyle bigText = new NotificationCompat.BigTextStyle();
        bigText.bigText(push.getMessage());

        String txtTitle = (push.getTitle() != null) ? push.getTitle() : getString(R.string.pushEmptyTitle);
        bigText.setBigContentTitle(txtTitle);

        NotificationCompat.Builder mBuilder =
                new NotificationCompat.Builder(this, NOTIFICATION_CHANNEL_FLYBITS)
                        .setContentText(push.getMessage())
                        .setSmallIcon(R.mipmap.ic_flybits_notification)
                        .setBadgeIconType(NotificationCompat.BADGE_ICON_SMALL)
                        .setVibrate(vibration)
                        .setStyle(bigText)
                        .setWhen(System.currentTimeMillis())
                        .setShowWhen(true)
                        .setAutoCancel(true);

        if (push.getTitle() != null) {
            mBuilder.setContentTitle(txtTitle);
        }

        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
            NotificationChannel mChannel = new NotificationChannel(NOTIFICATION_CHANNEL_FLYBITS, getString(R.string.pushChannel),
                    NotificationManager.IMPORTANCE_DEFAULT);

            // Configure the notification channel.
            mChannel.enableLights(true);
            mChannel.enableVibration(true);

            // Configure the notification channel.
            mNotificationManager.createNotificationChannel(mChannel);
        }

        int num = (int) System.currentTimeMillis();
        mNotificationManager.notify(num, mBuilder.build());
    }
}
```
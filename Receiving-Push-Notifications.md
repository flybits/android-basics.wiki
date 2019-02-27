[Getting relevant content](https://github.com/flybits/android-basics/wiki/Getting-Content) from the Experience Studio is an important component of the Flybits platform, however, it is by not means the only component. [Rules](https://github.com/flybits/android-basics/wiki/Creating-a-Context-Rule) not only dictate which content should be displayed within your application, they also dictates when push notifications should be delivered to the mobile application based on changing context values. Before implementing push notifications within your mobile application make sure you read the [push notification creation process](https://github.com/flybits/android-basics/wiki/Creating-Push-Notifications) through the Experience Studio.

The first step to enabling Flybits push notifications through code is to make sure that you have enabled the PushScope in the FlybitsManager class as indicated [here](https://github.com/flybits/android-basics/wiki/Connecting-To-Flybits). If you have connected to Flybits without the PushScope and are adding it now please make sure that you `disconnect` first or perform a fresh install of the application after you have uninstalled it.

### 1. Updating your build.gradle files
Make sure the following is added to your buildscript dependencies section of your Project\'s build.gradle file.
```gradle
classpath 'com.google.gms:google-services:4.2.0' //Or Update to Latest Version
```

Add google-services plugin to the end of your Module's build.gradle class
```gradle
apply plugin: 'com.google.gms.google-services'
```

Finally make sure that module has a google-services.json that is retrieved from your [Firebase Project](https://console.firebase.google.com) that you created [here](https://github.com/flybits/android-basics/wiki/Enabling-Push-Notifications).

### 2. Creating a FCM Push Receiver Service
Once you environment is set up with everything that you need for Firebase you need to create an Android Service class for retrieving push notification and displaying them to the end user. Below is an example of such a class.
```java
import android.content.Context;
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
            //Other Notification Options can be added here
            .build();

        manager.show();
    }
}
```

### 3. Updating your AndroidManifest.xml file
The last step to successfully enabling push notifications within your application is to add the newly created service from above to your AndroidManifest.xml file. This will allow your application to receive push notifications from Firebase.
```xml
<service android:name=".services.BasicsFCMReceiver">
    <intent-filter>
        <action android:name="com.google.firebase.MESSAGING_EVENT"/>
    </intent-filter>
</service>
```
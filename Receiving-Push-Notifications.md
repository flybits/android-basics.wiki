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
import com.flybits.android.push.models.newPush.DisplayablePush;
import com.flybits.android.push.models.newPush.Push;
import com.flybits.android.push.services.PushService;
import com.google.firebase.messaging.RemoteMessage;

import org.jetbrains.annotations.NotNull;

public class BasicsFCMReceiver extends PushService {

    @NotNull
    @Override
    public String getNotificationChannelId(@NotNull Push push) {
        /** 
          * Implement logic to determine which channel to display under or just return the same channel for all 
          * notifications. Remember please define all your Notifications channel something in your application
          * such as your application class.
          */
        return SOME_CHANNEL_ID;
    }

    @Override
    public int getNotificationIconRes(@NotNull DisplayablePush displayablePush) {
        //Implement logic to determine which icon to display or just return the same icon for all notifications
        return R.mipmap.ic_flybits_notification;
    }

    @Override
    public void onNonFlybitsPushReceived(@NotNull RemoteMessage remoteMessage) {
        //Implement logic if the application receives non-Flybits push notification
    }

    @Override
    public void onDisplayableFlybitsPushReceived(@NotNull DisplayablePush push) {
        super.onDisplayableFlybitsPushReceived(push);
        /** 
          * In case you want to use your own logic to display push notifications - remove super from above and 
          * implement logic
          */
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
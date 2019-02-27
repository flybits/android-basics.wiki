While enabling your application with [reserved context plugins](), sometimes you may want to collect `Context Values` from the device that are currently not supported by the Flybits Context SDK. You are in luck - there are 2 ways to collect and report this to the Flybits platform. The two different approaches include manual and automatic. Manual collection is very useful for reporting `Context Values` on events that happen inside your application like screen views/button clicks/etc. While automatic collection is set up once and periodically processes the `Context Values` and sends them automatically to Flybits regardless of whether or not the application is active.

## Registering for Custom Context Plugins
Before we look at both options, we need to create a `ContextData` class that can used by either the manual or automatic approaches. In this example let\'s create a Custom ContextData class that responsible for collecting information about whether or not the phone is connected to a headset/headphones.

### 1. Create a class that extends ContextData
Below is an example of the HeadphonesData class that retrieves whether or not a phone has a connected headset/headphones. This data collection is made in the constructor (not the most efficient way to do this but it's easier to explain the process). As part of the ContextData inheritance several methods need to be implemented including
* equals()
* fromJson(String)
* getPluginID()
* toJson()

The unique plugin identifier can be retrieved from the application's Flybits Project within the context plugin tab of the Developer Portal and should be returned in the `getPluginID()` method. The `toJson()` method should return a Json representation that should be sent to the server and should be structured based on the context plugin that you created.
```java
import android.content.Context;
import android.media.AudioDeviceInfo;
import android.media.AudioManager;
import android.os.Build;
import android.os.Parcel;
import android.os.Parcelable;
import com.flybits.context.models.ContextData;
import org.json.JSONException;
import org.json.JSONObject;

public class HeadphonesData extends ContextData implements Parcelable {

    private static final String YOUR_PROJECT_NAME = "LOOK IN CONTEXT PLUGINS TAB OF YOUR FLYBITS PROJECT FOR THIS VALUE";
    private boolean isConnected;

    public HeadphonesData(){}

    public HeadphonesData(Context context){
        super();

        //Figure out whether there is a headset connected when object is created
        AudioManager am = (AudioManager) context.getSystemService(Context.AUDIO_SERVICE);
        if (am == null)
            isConnected = false;

        if (Build.VERSION.SDK_INT < Build.VERSION_CODES.M) {
            isConnected = am.isWiredHeadsetOn() || am.isBluetoothScoOn() || am.isBluetoothA2dpOn();
        } else {
            AudioDeviceInfo[] devices = am.getDevices(AudioManager.GET_DEVICES_OUTPUTS);

            for (int i = 0; i < devices.length; i++) {
                AudioDeviceInfo device = devices[i];

                if (device.getType() == AudioDeviceInfo.TYPE_WIRED_HEADSET
                        || device.getType() == AudioDeviceInfo.TYPE_WIRED_HEADPHONES
                        || device.getType() == AudioDeviceInfo.TYPE_BLUETOOTH_A2DP
                        || device.getType() == AudioDeviceInfo.TYPE_BLUETOOTH_SCO) {
                    isConnected = true;
                }
            }
        }
        isConnected = false;
    }

    protected HeadphonesData(Parcel in){
        super();
        this.isConnected = in.readInt() == 1;
        setTime(in.readLong());
    }

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (o == null || getClass() != o.getClass()) return false;

        HeadphonesData that = (HeadphonesData) o;
        return isConnected == that.isConnected;
    }

    @Override
    public void fromJson(String json) {
        try {
            JSONObject jsonObj  = new JSONObject(json);
            isConnected = jsonObj.getInt("isConnected") == 1;

        }catch (JSONException exception){}
    }

    @Override
    public String getPluginID() {
        return "ctx."+YOUR_PROJECT_NAME+".headset";
    }

    @Override
    public String toJson() {
        JSONObject object = new JSONObject();
        try {
            object.put("isConnected", isConnected);
        }catch (JSONException exception){}

        return object.toString();
    }

    @Override
    public int describeContents() {
        return 0;
    }

    @Override
    public void writeToParcel(Parcel dest, int flags) {
        dest.writeInt(isConnected ? 1 : 0);
        dest.writeLong(getTime());
    }

    public static final Creator<HeadphonesData> CREATOR = new Creator<HeadphonesData>() {
        public HeadphonesData createFromParcel(Parcel in) {
            return new HeadphonesData(in);
        }

        public HeadphonesData[] newArray(int size) {
            return new HeadphonesData[size];
        }
    };
}
```

### 2a. Manually sending data
As the constructor with the context parameter indicates, object creation will determine whether or not a headset/headphones are connected to the phone. If the application is designed to manually send this data - such as when the application is launched - then you simply call the `updateNow(...)` method and the `Context Value` will be retrieved and sent to the server immediately. 
```java
HeadphonesData data = new HeadphonesData(getContext());
data.updateNow(getContext(), new BasicResultCallback() {
    @Override
    public void onSuccess() {
        //Successfully sent Context Value to server
    }

    @Override
    public void onException(FlybitsException exception) {
        //Something went wrong. Check the exception.
    }
});
```
### 2b. Automatically Sending Data
Sometimes the application may want to periodically check whether or not the phone has a headset/headphones connected in order to take some action on this information (A headset might not be the great example but any type of sensor can be used). This includes when the application is not running. In order to create an automatic reporting mechanism a `FlybitsContextPluginService` class must be extended. Below is an example.
```java
import android.os.Bundle;
import android.util.Log;
import com.flybits.context.models.ContextData;
import com.flybits.context.services.FlybitsContextPluginService;

public class HeadphonesService extends FlybitsContextPluginService {

    private final static String _TAG = "PluginHeadphones";

    @Override
    public ContextData getData() {
        //This is where the data should be retrieve - in this case the HeadphonesData constructor handles this.
        return new HeadphonesData(getContext());
    }

    @Override
    public String[] getRequiredPermissions() {
        //Add permissions that need to be checked to make sure they are granted to continue.
        return new String[0];
    }

    @Override
    public void initialize(Bundle bundle) {
        Log.d(_TAG, "Activated: HeadphonePluggedInService");
    }

    @Override
    public boolean isSupported() {
        //Perform check to make sure proper permissions are granted as well any hardware checks for support.
        return true;
    }
}
```

### 3b. Automatically Sending Data - AndroidManifest.xml
In order to register for automatically collecting custom `Context Values` associated to whether or not the headset/headphones are currently connected, you need to add the Service from the previous section to the AndroidManifest.xml file as shown below.
```xml
<service android:name=".services.HeadphonesService"
    android:permission="com.google.android.gms.permission.BIND_NETWORK_TASK_SERVICE"
    android:exported="true">
    <intent-filter>
        <action android:name="com.google.android.gms.gcm.ACTION_TASK_READY"/>
    </intent-filter>
</service>
```

### 4b. Automatically Sending Data - Starting/Stopping the Service
Finally, the last step to automatically starting/stopping the collection of custom `Context Values` is to register for a `GcmNetworkManager` Task. Currently all FlybitsContextPluginServices are GcmTaskServices - however in the near future they will be converted to `WorkManager Tasks`. Below is an example of how you can construct such a task. This should be constructed and scheduled whenever you would like the Service to start collecting data.
```java
GcmNetworkManager mGcmNetworkManager = GcmNetworkManager.getInstance(getActivity());
PeriodicTask.Builder task = new PeriodicTask.Builder()
    .setTag(HeadphonesService.class.getSimpleName())
    .setPeriod(TimeUnit.MINUTES.toSeconds(UPDATE_TIME))
    .setFlex(TimeUnit.MINUTES.toSeconds(UPDATE_TIME))
    .setUpdateCurrent(true) //Optional
    .setPersisted(true) //Optional
    .setRequiredNetwork(PeriodicTask.NETWORK_STATE_ANY) //Optional
    .setService(HeadphonesService.class);
mGcmNetworkManager.schedule(task.build());
```

and to stop the service from running when it is no longer needed.
```java
GcmNetworkManager mGcmNetworkManager = GcmNetworkManager.getInstance(getActivity());
try {
    mGcmNetworkManager.cancelTask(HeadphonesService.class.getSimpleName(), HeadphonesService.class);
} catch (IllegalArgumentException ex) {
    //Something went wrong
}
```
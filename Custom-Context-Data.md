While enabling your application with [Reserved Context Plugins](), sometimes you may want to collect `Context Values` from the device that are currently not supported by the Flybits Context SDK. You are in luck there are 2 ways to collect and report this to the Flybits server. The two different approaches include manual and automatic. Manual collection is very useful for reporting `Context Values` on events that happen inside your application like screen views/button clicks/etc. While automatic collection is set up once and periodically processes the `Context Values` and sends them automatically to Flybits regardless of whether or not the application is active.

## Registering to Custom Context Plugins
Before we look at both options, we need to create a `ContextData` class that can used by either the manual or automatic approaches. In this example let\'s create a Custom ContextData class that responsible for collecting information about whether or not the phone is connected to a headset/headphones.

### 1. Create a class that extends `ContextData`
Below is an example of the HeadphonesData class that retrieves whether or not a phone has a connected headset to. This data collection is made in the constructor (not the most efficient way to do this but it's easier to explain the process). As part of the ContextData inheritance several methods need to be implemented including
* equals()
* fromJson(String)
* getPluginID()
* toJson()
The unique Plugin Identifier can be retrieved from the application's Flybits Project within the Context Plugin tab of the Developer Portal and should be returned in the `getPluginID()` method. The `toJson()` method should return a Json representation that should be sent to the server and should be structured based on the Context Plugin that you created.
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
As the constructor with the Context parameter indicates, object creation will determine whether or not a headset is connected to the phone. If the application is designed to manually send this data - such as when the application is launched - when you simply call the `updateNow(...)` method and the `Context Value` will retrieved and sent to the server immediately. 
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
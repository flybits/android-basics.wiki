In the [creating Context Rules](https://github.com/flybits/android-basics/wiki/Creating-a-Context-Rule) section, the concept of `Rules` and `Context Values` was introduced. `Rules` allow the Experience Studio user to define what entities (eg. Content/Push) an application has access to. `Rules` are comprised of different types of `Context Values` including values that are retrieved from the mobile device such as battery, network connectivity, etc. Without these values it is possible that a `Rule` should not successfully evaluated as true - it really depends on the `Rule` that the Experience Studio user creates.

Based on the application needs - each application should define which `Contexts` should be collected by the Flybits SDK and which data should be reported to the Flybits system for processing.

Remember to enable the ContextScope as part of the FlybitsManager initialization process and include the time to upload Context data as part of the constructor object.

## Registering for Reserved Context Plugins
Reserved Context Plugins refers to `Contexts` that come out of the box from the Flybits Context SDK. These include `Contexts` such as Battery, Network Connectivity, Location (assuming proper permissions are enabled), with many others. A full list of supported `Contexts` can be found under the `ReservedContextPlugin` enum.

### 1. Registering the Service inside the AndroidManifest.xml
The first step to enabling Context collection/reporting is to enable the Service through the AndroidManifest.xml file. Below is an example of the Service that should be added - in this case for collecting Battery information about the device.
```xml
<service android:name="com.flybits.context.plugins.battery.BatteryContextPluginService"
    android:permission="com.google.android.gms.permission.BIND_NETWORK_TASK_SERVICE"
    android:exported="true">
    <intent-filter>
        <action android:name="com.google.android.gms.gcm.ACTION_TASK_READY"/>
    </intent-filter>
</service>
```

Make sure you change the name for the rest of Context Services.

### 2. Define your Reserved Context Plugin
In order to start collecting `Contexts` you need to start the Service that is responsible for the collection. To start a Reserved Context Plugin you must first define a `FlybitsContextPlugin` object with a few options that will indicate how your Plugin will function.
```java
FlybitsContextPlugin plugin = new FlybitsContextPlugin.Builder(ReservedContextPlugin)
    .setRefreshTime(UPDATE_TIME, UPDATE_TIME, TimeUnit.MINUTES)
    .build();
```
### 3. Start the Reserved Context Plugin
Once your FlybitsContextPlugin is defined you can simply start it by calling the ContextManager.start method.
```java
ContextManager.start(getContext(), plugin);
```

### 4. Stop the Reserved Context Plugin
When you no longer need to collect `Context Values` (such as on a log out), make sure that you stop all your services.
```java
ContextManager.stop(getContext(), plugin);
```
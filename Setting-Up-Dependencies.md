At this moment there are 3 Android dependencies (SDKs) that you may decide to use in your Android application based on the needs of your application. If you are unsure which dependency to use, we recommend adding them all and removing them in the future if you realize that they are not needed. Below is the snippet that should be added to your module's build.gradle file under the dependencies section.

    implementation "com.flybits.v3:context:${lastest_flybits_lib}"
    implementation "com.flybits.v3:kernel:${lastest_flybits_lib}"
    implementation "com.flybits.v3:push:${lastest_flybits_lib}"

Each SDK has its own set of functionality and depending on your application's needs you may only choose to implement one or all 3 SDKs. Below a description of each SDK's functionality is outlined, based on this you should be able to determine which SDK(s) you should include in your application. Once again if you are not sure, add them all and you can remove them later.

### Context SDK
The Context SDK is responsible for reporting context data about a device including things such as Location, Battery Life, Network Connectivity, etc. This data can be reported automatically through the SDK or manually upon request from the application.

### Kernel SDK
The Kernel SDK is responsible for retrieving relevant Content from the Flybits platform. Content is deemed to relevant if it is associated to an Experience within the your Project's Experience Studio and that Experience either has no rule or it evaluates true for a particular user/device.

### Push SDK
The Push SDK is responsible for registering to Flyits push notifications, receiving push notifications from the platform as well as displaying them on the device. Depending on the needs of the application, functionality such as displaying push notification can be overridden if the application developer has their own way of displaying them.
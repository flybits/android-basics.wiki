## Connecting To Flybits

Once you have successfully imported the [Android Dependencies](https://github.com/flybits/android-basics/wiki/Setting-Up-Dependencies) and synced, you will be ready to connect your application to your previously [created Flybits Project](https://github.com/flybits/android-basics/wiki/Creating-a-Flybits-Project). 

### Creating a FlybitsManager

The process of connecting/disconnecting from Flybits is done through the `FlybitsManager` class. The `FlybitsManager` has a `Builder` class that helps you create a `FlybitsManager` that is most suitable for your needs. There are various optional methods depending on the needs of your application. Below is an example of the `FlybitsManager.Builder` instantiation with all the methods set. **Make sure you implement only the ones you need**
```java
String PROJECT_ID_FROM_DEV_PORTAL = "";
        
FlybitsManager manager = new FlybitsManager.Builder(getContext()) 
    .setProjectId(PROJECT_ID_FROM_DEV_PORTAL)
    //Add Kernel Scope which is responsible for retrieving Content.
    .addScope(KernelScope.SCOPE)
    //Add Push Scope which is responsible for receiving Push notification from Firebase.
    .addScope(PushScope.SCOPE)
    //Add Context Scope which is responsible for sending Context data to Flybits
    .addScope(ContextScope.SCOPE)
    //Enable logging inside the logcat
    .setDebug()
    //Set the language that the SDK should attempt to retrieve Content for. The default is the device language
    .setLanguage()
    .build();
```

### Connecting To FlybitsManager

Once you have constructed your `FlybitsManager` object you will be able to connect to Flybits using the `connect(IDP, ConnectionResultCallback)` method as seen below.

```java
manager.connect(idp, new ConnectionResultCallback() {
    @Override
    public void onConnected() {
        //You are connected to Flybits! Happy coding
    }

    @Override
    public void notConnected() {
        //Something has gone wrong ... this is an unexpected state
    }

    @Override
    public void onException(FlybitsException exception) {
        //Something has gone wrong ... check the exception
    }
});
```

### Choosing an IDP

In order to successfully connect to Flybits, the application must decide how to authenticate the session between Flybits and the application. Currently, the Flybits SDKs support 4 different types of authentication performed through one of the specified IDP classes as indicates below.

* **Anonymous authentication** creates an anonymous connection between the device and Flybits. Using this method a unique session is created every time the `connect(...)` method of the `FlybitsManager` is called. If a user changes devices their session is not ported over so saving settings is not possible with this method.

`AnonymousIDP idp = new AnonymousIDP();`

* **Flybits authentication** creates a connection using an email and password. Using this method allows people to change devices with their settings automatically porting to the new device.

`FlybitsIDP idp = new FlybitsIDP("SOME EMAIL", "SOME PASSWORD");`

* **Signed Request authentication** creates a connection using a private/public key combination. The public key is uploaded to the Flybits Developer Portal and the Access token sent with this IDP is authenticated against. If you would like to use this method please contact support@flybits.com for additional information.

` SignedIDP idp = new SignedIDP("SOME ACCESS TOKEN", "SOME SIGNATURE");`

* **OAuth authentication** creates a connection using a 3rd Party OAuth provider such as Facebook or Google.

`OAuthIDP idp = new OAuthIDP(OAuthIDP.SupportedIDP.FACEBOOK, "SOME ACCESS TOKEN", "SOME CLIENT ID");`

### Disconnecting From FlybitsManager

The opposite of connecting to through the FlybitsManager is to `disconnect`. `The connect(...)` method is responsible for making the initial connection to Flybits while disconnect is responsible for severing that connection. The combination of connecting/disconnecting should be used lightly - consider it as enable/disable functionality - **IT SHOULD NOT BE CALLED EVERY TIME YOUR APPLICATION IS STARTED AND DESTROYED**. Below is an example of disconnecting.

```java
manager.disconnect(new BasicResultCallback() {
    @Override
    public void onSuccess() {
        //You are disconnected from Flybits ... sad.
    }

    @Override
    public void onException(FlybitsException exception) {
        //Something has gone wrong ... check the exception
    }
});
```

### Is there a valid Flybits connection set up?

Since we do not want to call the `connect(...)` method every time, we need a way to determine whether or not the application currently has a connection or not. The simplest way to do this is to check where or not there is a valid connection as indicated below.

```java
FlybitsManager.isConnected(getContext(), true, new ConnectionResultCallback() {
    @Override
    public void onConnected() {
        //You are connected proceed normally.
    }

    @Override
    public void notConnected() {
        //Unfortunately you are not connected. Make sure the Flybits `connect(...)` is called before displaying
        //any Flybits Content because guess what ... it won't show
    }

    @Override
    public void onException(FlybitsException exception) { 
        //Something has gone wrong ... check the exception
    }
});
```
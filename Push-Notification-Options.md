[Receiving notifications](https://github.com/flybits/android-basics/wiki/Receiving-Push-Notifications) is an important factor for getting your users to engage with your application. However, there may be many cases where a user accidentally swipes the notification away or they may want to go back in time to see the different notifications that have been sent to them. This is where a history of push notifications is critical for getting the application to improve its functionality. 

### Getting Push Notifications
Retrieving push notifications that have been sent to the application can be done through the PushAPIManager.get(...) static method as shown below.

```java
/************************************************************************
 * Step 1 - Define the filters for retrieving the notifications
 ***********************************************************************/
PushQueryParameters parameters = new PushQueryParameters.Builder()
    .setPaging(NUMBER_OF_ITEMS_TO_DISPLAY, 0)
    .setCaching(10)
    //Other options are available
    .build();

/************************************************************************
 * Step 2 - Get the notifications
 ***********************************************************************/
PushAPIManager.get(getActivity(), parameters, new PagedResultCallback<Push>() {
    @Override
    public void onSuccess(ArrayList<Push> items) {
        //Display the push notifications
    }

    @Override
    public void onException(FlybitsException exception) {
        //Something went wrong! Checkout the exception.
    }

    @Override
    public void onLoadedAllItems() { }
});
```

### Deleting Push Notifications
Sometimes your users may want to delete notifications that they no longer care about. To do this they should call the delete(...) method inside the PushAPIManager class as seen below.
```java
/************************************************************************
 * Step 3 - Delete specific push notification
***********************************************************************/
PushAPIManager.delete(pushNotificationID, getContext(), new BasicResultCallback() {
    @Override
    public void onSuccess() {
        //Successfully deleted push notification
    }

    @Override
    public void onException(FlybitsException exception) {
        //Something went wrong! Checkout the exception.
    }
});
```
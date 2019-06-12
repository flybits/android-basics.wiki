Recording Content and Push Analytics is an important aspect of showing the outcome of your experiences. Once you have created all the Content and Push Notifications, the mobile client should report back analytics based on actions taken by the user on each entity. Currently the SDKs provide convenience methods to record analytics on Flybits Content and Push notifications.

### Content Analytics
Once you have retrieved your desired Flybits Content as described [here](https://github.com/flybits/android-basics/wiki/Getting-Content) you can take two main actions on the Content;
* trackViewed : indicates that Content as been viewed
* trackEngaged : indicates that Content as been clicked

In order to declare these events, you need to instantiate the ContentAnalytics class which contains the two methods described above as seen in the example below.

```java
ContentAnalytics analytics = new ContentAnalytics(context);
//On Content Views
analytics.trackViewed(content, timeinMilli);

//On Content Clicks
analytics.trackEngaged(content, timeInMilli);
```
It is completely up to the application developer to define what is considered a Content view and a Content engaged. In some cases a view might occur when the item is in a list and the user scroll to it, in order cases maybe only the first item is ever viewed. Either way it is to the discretion of the developer how they would like the analytics to be recorded.

### Push Analytics
Push analytics function very similarly to the Content analytics, they have viewed and engaged methods that indicate what action is being performed. Below is an example of how Push analytics are instantiated and set.

```java
PushAnalytics analytics = new PushAnalytics(context);
//On Push Views
analytics.trackViewed(push, timeinMilli);

//On Push Clicks
analytics.trackEngaged(push, timeInMilli);
```
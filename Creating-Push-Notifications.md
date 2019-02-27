Once you have properly [enabled push notifications](https://github.com/flybits/android-basics/wiki/Enabling-Push-Notifications) through both Firebase and Flybits, you can start creating different types of push notifications through the Experience Studio. In order to manage push notification navigate to the push notification tab of your Project's Experience Studio where you will be able to see all the previously created push notifications. Now let\'s create a new push notification and send it to users of our application. Click on the `+ NEW PUSH NOTIFICATION` button. The first step to successfully building a Flybits push notification is to enter certain metadata about the push notification including the Name and any labels that may be associated to it.

![Experience Studio Push Step 1](https://github.com/flybits/android-basics/blob/master/screenshots/es-push-step1.png)

The second step to creating your first Flybits push notification is to enter the title/message that you would like to send to the user. The title and message should be determined by the Experience Studio user and will be displayed to the end user based on what the notification is trying to achieve. If your application supports multiple languages you will be able to enter the text for the various languages (make sure you enable multi-language support from the Developer Portal). Additionally, you can choose from three different types of notifications including, Basic, Web, and Content. 
1. Basic notifications are used for informational purposes to inform the user of something - in most cases tapping on such a push notification should take the user to the dashboard of the application.
2. Web notifications are used to direct the user to a website when they tap on the notification - this will bypass the application.
3. Content notifications are used to direct the user into the application and take them to the Content that was associated to the push notification as a deep link.

![Experience Studio Push Step 2](https://github.com/flybits/android-basics/blob/master/screenshots/es-push-step2.png)

The final step to creating your Flybits push notification is to indicate the method of delivery. There are also a number of options to reduce the amount of notifications that are sent to a user. These options will be described later in this section. Currently there are two different types of Delivery Methods; manual and automatic.

### Manual Notifications
Manual notifications are push notifications that are sent on a per need basis, meaning they are triggered manually by the Experience Studio user whenever they need to send a specific notification at a specific time. 

Manual notifications can either be sent to `Everyone` in the system or to people who have a specific `Rule` evaluated as true during the time of sending. Below is an example of a manual notification based on the previously created `My First Rule`. By selecting the `SEND NOW` button in the below example, everyone who has the `My First Rule` true at this moment will receive the push notification. However, you can save it for later, whenever you chose to send it, it will send it to people who evaluate the Rule as true.

![Experience Studio Push Step 3a](https://github.com/flybits/android-basics/blob/master/screenshots/es-push-step3a.png)

### Automatic Notifications
Automatic notifications, on the other hand, are more useful in cases where you want changing contextual values to automatically send notifications to users without Experience Studio engagement. It can be very tedious to have someone constantly use the Experience Studio to send notifications, so we may want to set up a notification that the system automatically sends when the `Rule` associated to the push notification changes its evaluation states from false to true. Below is an example of a push notification that should be sent every time a user's context changes cause the rule `My First Rule` is evaluated to `true` from a previous `false` state.

![Experience Studio Push Step 3b](https://github.com/flybits/android-basics/blob/master/screenshots/es-push-step3b.png)

In addition, automatic notification have the ability to limit the number of push notifications that are sent to users. The reason for this is that you may have a `Rule` that is triggered when someone walks by a specific location. A user may walk by that location several times a day - we may not want to send them a notification every time but limit it to once/twice a day, etc. Therefore, the following options can be added to automatic notifications.
1. Send Delay: The amount of time that the system should wait before sending the push notification. If during the wait time the rule becomes false - the notification **WILL NOT** be sent.
2. Message Cycle: Indicates what is the maximum number of this notification that can be sent to a user. There is an option to reset this number back to 0 after a specific time period passes. This allows the Experience Studio to set up that a maximum number of push notifications sent to 1 per day for example.
3. Throttle message: Indicates that every `nth` user should receive the push notification. For example, if you put 3 and three people have the rule evaluate as true only 1 of those users will receive the push notification.
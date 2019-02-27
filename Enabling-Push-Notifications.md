The first step to enabling Push Notifications within your Flybits project is to create a [Firebase Project](https://console.firebase.google.com). Firebase is the system for which Google delivers push notification to application, hence you must first create a Firebase Project as indicated below.

![Firebase](https://github.com/flybits/android-basics/blob/master/screenshots/firebase-create.png)

For enabling Firebase, there is a standard process which will be summarized here - this is by no means the exact steps that should be followed but rather a summary to help developers who have not gone through this process. Once you have selected the `Add Project` button on the [Firebase Console](https://console.firebase.google.com), fill out the project information page based on your project as indicated below.

![Firebase Project Creation](https://github.com/flybits/android-basics/blob/master/screenshots/firebase-create-2.png)

Once your Firebase project has been created, you need to add an Android App to the project.

![Firebase Project](https://github.com/flybits/android-basics/blob/master/screenshots/firebase-project.png)

By going through Firebase's 4 step process, your Android application will be have firebase enabled and your application will be able to receive push notification successfully. Below is an example of Step 1 being filled out for the this Basics project.

![Firebase Project Filled](https://github.com/flybits/android-basics/blob/master/screenshots/firebase-app-fill.png)

Once your Android application is enabled with Firebase, you need to set up Flybits Push notifications through your Flybits Project's Developer Portal. Before this can be done you need to copy the `Server Key` from the Firebase project. In order to get the `Server Key` you need to go to the Settings page of your Android Application inside the Firebase console, from there select the `Cloud Messaging` tab and copy the `Server Key`.

![Firebase Settings](https://github.com/flybits/android-basics/blob/master/screenshots/firebase-settings.png)

Once the `Server Key` is copied you need to add it to your Flybits Project. To do this, go to the [Flybits Dev Portal](https://devportal.flybits.com/#/projects) and select your Project of interest. From the main Project overview page, select the `Push Settings` tab and enter the `Server Key` inside the FCM Settings section as indicated below.

![Developer Portal Push Settings](https://github.com/flybits/android-basics/blob/master/screenshots/dp-push-key.png)
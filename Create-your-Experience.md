Once you have created all the Content Instances - as described in the [Creating Flybits Content Instance section](https://github.com/flybits/android-basics/wiki/Creating-Flybits-Content-Instance) - you will need to associate 1 or more Content Instances to an Experience in order to be able to retrieve it from the mobile application. 

An **Experience** in the Flybits ecosystem is the combination of a single Context Rule and 1 or more Content Instances. An Experience is the entity in Flybits that determines whether or not Content Instances are deemed to be relevant to a mobile application. When a Context Rule is satisfied (evaluated to true) based on a user's Context values (eg. location, battery, network, etc.) then all the Content Instances that are part of that Experience will be activated for that application user. Additionally, if you create an Experience without a Context Rule it means that all Content Instances within that Experience are available to everyone in the system.

To create an Experience you need to click on the `+ NEW EXPERIENCE` button on the Experiences tab of your project's Experience Studio.

![Experience Studio](https://github.com/flybits/android-basics/blob/master/screenshots/es-initial.png)

In the New Experience page you have 3 sections, the left most section is the definition of the Experience including the Name, Description and Labels associated to the Experience. The middle section allows you to choose the Context Rule that should be fulfilled by the end user in order for the Content Instance to be available to them. Only one Context Rule can be chosen per Experience in order to avoid collisions. The right most section is a list of Content Instances that can be chosen to be activated once the Context Rule is evaluated as true. You can choose 1+ Content Instances.

![Experience Entered](https://github.com/flybits/android-basics/blob/master/screenshots/es-experience-creation.png)

Once you have finished entering your Experience, you will need to click the `CREATE` on the bottom right for the Experience to create it. Once you create the Experience, it is put in a deactivated state which you as the Experience Studio user have to activate in order for the application to be to retrieve Content Instances that are part of the Experience.

![Experience Created](https://github.com/flybits/android-basics/blob/master/screenshots/es-experience-created.png)
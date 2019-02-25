Once you [create a Content Instance](https://github.com/flybits/android-basics/wiki/Creating-Flybits-Content-Instance), you will need to make it available to your end users. As Flybits prides itself in making Content available based a thorough Rule Engine, you will need to create rules that are activated based on your users' Context values that are being reported from the device, server APIs, or uploaded .csv files. Before Context values are uploaded let's create a simple Rule that will be used to deliver Content Instances to the application users.

To create a Context Rule you need to click the `+ NEW CONTEXT RULE` under the Context Hub tab.

![Rule Creation](https://github.com/flybits/android-basics/blob/master/screenshots/es-rule-creation.png)

In the New Context Rule page you have 3 sections, the left most section is the definition of the Context Rule including the Name, Description and Labels associated to the Experience. The middle section allows you to define the rule itself, your Context Rule can be as simple as IF `A <t 10` (where A is a Context Value) or complex such as IF `(((A AND B AND C) OR (D AND E)) AND (F OR G))`. The Rule Engine can create complex equations as well however some of these features are not currently available on the UI, for more support please contact support@flybits.com. The right most section of the screen contains a list of all the Contexts/Rules that you would like to use in order to create the Context Rule.

Let's create a fairly basic rule that reads out `Battery is greater or equal to 80 AND user is located at 175 Bloor Street East, Toronto`. 

The first step to fill out the information about the Battery. You can fill the Battery Context in the dropdown list of Context and select it. Once selected, you can choose the attribute you want to target through the dropdown - in this case Battery Level. Finally enter your equation, the above example should like the following

![Battery Context](https://github.com/flybits/android-basics/blob/master/screenshots/es-battery-context.png)

Once the battery is filled out - do not click the save button - you need to enter the Area Context. Click on the `Add a Plugin or Rule from the right-side menu` in the middle section and find the Area Context. Once you select the Area Context, under the list of Attributes you should select inArea. Once the attribute is selected you can either create a new location or choose from a list of previously created locations. If you choose to create a new location the screen below is what you will see.

![Area Context](https://github.com/flybits/android-basics/blob/master/screenshots/es-rule-area.png)

followed by the screen below once the address is selected.

![Area Context Filled Out](https://github.com/flybits/android-basics/blob/master/screenshots/es-area-final.png)

Once your rule is ready for creation, click on the `Save` button and the rule should be displayed in your list of rules.

![Context Hub](https://github.com/flybits/android-basics/blob/master/screenshots/es-rule-created.png)


## Creating Flybits Content Template

Once you have [created your first Flybits project](https://github.com/flybits/android-basics/wiki/Creating-a-Flybits-Project) through the Developer Portal, and [connected to Flybits using the Flybits Manager](https://github.com/flybits/android-basics/wiki/Connecting-To-Flybits) - it is time to create your first Content that should be displayed to the user. Before we get into the code, let\'s create Content inside the newly created Flybits Project. 

### Build your first Content Template

Let's go back to the Developer Portal and inside your project select the **Content Templates** tab. From here we should create our first template which will be used to create Content for. Select the _Create a content template_ option, which should be first box that you see.

![Create Content Template](https://github.com/flybits/android-basics/blob/master/screenshots/dp-create-template.png)

Upon selecting the Create Content Template option you will be taken to a new screen where you will need to fill out some metadata about the Content Template such as a name, description, image, template id, labels, etc. A filled out one can be found below.

![Filled out Content Template Metadata](https://github.com/flybits/android-basics/blob/master/screenshots/dp-template-initial.png)

Once the metadata is filled out with need to define the structure of the Content so that someone filling out the information from the Experience Studio can do it quickly and easily. Think of the content template structure as a json representation of the content with a nice user interface. You can start adding fields/attributes to your Content Template using the `+` below the metadata located to the right of the `Structure` label. Currently we support 16 different types of Content fields - but this list is always improving.

![Content Template field options](https://github.com/flybits/android-basics/blob/master/screenshots/dp-content-field-types.png)

Below is an example of a filled out Content template that represents an item on a menu for a restaurant. When creating your template make note of the `Field Key` for each option as that's how your Content fields will be identifiable.

![Filled out Content Template](https://github.com/flybits/android-basics/blob/master/screenshots/dp-template-fields.png)

Once you are satisfied with your Content Template, select the `Create Template` button on the top right.

![Content Template Finished](https://github.com/flybits/android-basics/blob/master/screenshots/dp-created-template.png)
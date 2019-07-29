Once you have successfully connected to the [FlybitsManager](https://github.com/flybits/android-basics/wiki/Connecting-To-Flybits), you will be able to retrieve content based on the Experiences that you have [set](https://github.com/flybits/android-basics/wiki/Create-your-Experience). Remember that an Experience must be active and the Rule you create must be evaluated as true for the application user in order for them to see any content. The easiest way to test this out is to create an Experience without a `Rule` as that indicates that everyone should get the content instances that are associated to that Experience. 

In order to retrieve content, you need to make sure you that you have activated the `KernelScope` as part of your FlybitsManager connection process. Once you FlybitsManager is connected you can call the Kernel SDK's `Content.get(...)` static method in order to retrieve relevant content instances. Below is an example of such a call.

```java
ContentParameters parameters = new ContentParameters.Builder()
    //Set the limit and offset for paging purposes
    .setPaging(10, 0)
    //Indicates that you only want to retrieve Content that was created using the "menuitem" Content Template
    .setTemplateType("menuitem")
    //Indicates that you only want to retrieve relevant Content that contains the "A" label
    .setLabels("A")
    //Indicates that you want to cache the first 10 entries from this request under the key CACHING_KEY_RELEVANT
    .setCaching(CACHING_KEY_RELEVANT, 10)
    //Get Content that are within the "Radius" of a specific location (latitude, longitude) 
    .setLocation("address", Latitude, Longitude, Radius)
    .build();

Content.get(getContext(), parameters, new PagedResultCallback<Content>() {
    @Override
    public void onSuccess(ArrayList<Content> items) {
        //Yay you retrieved your first list of Flybits Content.
    }

    @Override
    public void onException(FlybitsException exception) {
        //Indicates that that there was an error with your request.
    }

    @Override
    public void onLoadedAllItems() {
        //Indicates that no more items can be retrieved and you have reached the end of the list.
    }
});
```

You may choose to get all the content instances that are relevant to the user or you may choose to filter the results based on options such as `labels`, `pages`, `templates`, `location`, etc. in order to provide the best experience for your users. This is done using the `ContentParameters` class as seen in the code snippet above. You also have the ability to cache the information so that it can be used in an offline mode.

Once you have retrieved your list of relevant content instances you need to parse them into the correct objects so that those objects can be displayed to your end users. Apart for any custom business logic that you want to add to your application. The parsing of the content instance is done through content data classes, which will looks very similar to the content templates that you created through your Developer Portal. Let\'s create a content data class based on the content template that we created [here](https://github.com/flybits/android-basics/wiki/Creating-Flybits-Content-Template) as seen below.

![Filled out Content Template](https://github.com/flybits/android-basics/blob/master/screenshots/dp-template-fields.png)

This template a number of text fields (Strings) and an object inside the root object called Nutrition. A corresponding content data class will look like the following.

```java
public class MenuOption implements Parcelable {
    public String name;
    public String description;
    public String price;
    public Nutrition nutrition;

    public MenuOption(){}

    protected MenuOption(Parcel in) {
        name = in.readString();
        description = in.readString();
        price = in.readString();
        nutrition = in.readParcelable(Nutrition.class.getClassLoader());
    }

    @Override
    public void writeToParcel(Parcel dest, int flags) {
        dest.writeString(name);
        dest.writeString(description);
        dest.writeString(price);
        dest.writeParcelable(nutrition, flags);
    }

    @Override
    public int describeContents() {
        return 0;
    }

    public static final Creator<MenuOption> CREATOR = new Creator<MenuOption>() {
        @Override
        public MenuOption createFromParcel(Parcel in) {
            return new MenuOption(in);
        }

        @Override
        public MenuOption[] newArray(int size) {
            return new MenuOption[size];
        }
    };
}
```

and

```java
public class Nutrition implements Parcelable {

    public String calories;
    public String isVegetarian;
    public String isGlutenFree;

    public Nutrition(){}

    protected Nutrition(Parcel in) {
        calories = in.readString();
        isVegetarian = in.readString();
        isGlutenFree = in.readString();
    }

    @Override
    public void writeToParcel(Parcel dest, int flags) {
        dest.writeString(calories);
        dest.writeString(isVegetarian);
        dest.writeString(isGlutenFree);
    }

    @Override
    public int describeContents() {
        return 0;
    }

    public static final Creator<Nutrition> CREATOR = new Creator<Nutrition>() {
        @Override
        public Nutrition createFromParcel(Parcel in) {
            return new Nutrition(in);
        }

        @Override
        public Nutrition[] newArray(int size) {
            return new Nutrition[size];
        }
    };
}
```

**It is very important to note that your attributes must be public and you must have an empty constructor as part of your classes.**

Now that you have your content data classes ready let\'s parse the content we retrieved from the first code snippet on this page. Take a look at the `onSuccess(...)` method.

```java
Content.get(getContext(), parameters, new PagedResultCallback<Content>() {
    @Override
    public void onSuccess(ArrayList<Content> items) {
        for (Content item : items){
            //Make the item is of the type you want (Get this from your Content Template in the Dev Portal
            if(item.getType().equals(MENU_ITEM_TYPE)){
                try {
                    MenuOption menuOption = item.getData(getContext(), MenuOption.class);
                    //Do Something with your new Item - like add it to a RecyclerView
                }catch (FlybitsException exception){
                    //You MenuOption does not form the same structure as the Content Template that you created in your Project. Please confirm you Content Data class.
                }
            }
        }
    }

    @Override
    public void onException(FlybitsException exception) {}

    @Override
    public void onLoadedAllItems() {}
});
```
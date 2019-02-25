Once you have successfully connected to the [FlybitsManager](https://github.com/flybits/android-basics/wiki/Connecting-To-Flybits), you will be able to retrieve Content based on the Experiences that you have [set](https://github.com/flybits/android-basics/wiki/Create-your-Experience). Remember that an Experience must active and the Rule you create must be evaluated as true for the end user in order for them to see any Content. The easiest way to test this out is to create an Experience without a Rule as that indicates that everyone should get the Content Instances that are associated to that Experience. 

In order to retrieve Content you need to make sure you that you have activated the `KernelScope` as part of your FlybitsManager connection process. Once you FlybitsManager is connected you can call the Kernel SDK's Content.get(...) static method in order to retrieve relevant Content Instances. Below is an example of such a call.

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
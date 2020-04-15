### Notes
- It is worth having a look at [Using the BHoM](https://github.com/BHoM/documentation/wiki/Using-the-BHoM) section and the rest of Revit_Toolkit Wiki before reading this page.
- All scripts are presented in both [Grasshopper](Push-in-Grasshopper) and [Dynamo](Push-in-Dynamo). All source files are available in [samples](https://github.com/BHoM/samples/tree/master/Revit_Toolkit).
- It is highly recommended to switch to **_Manual_** mode when working with Dynamo and BHoM.

### Pushing elements
As mentioned in [Push to Revit basics](Push-to-Revit-basics#objects) section, Revit element types are name matched BHoM object properties. Therefore, the only property that is relevant for `Construction` of BHoM walls and floors as well as `Property` of BHoM framing elements is their name - all others will be simply ignored on Push.

The scripts below show how to push a primitive building to Revit. To make that happen, **family types with names used in the script need to be loaded to the model**. [`PushType`](Push-types) is set to CreateOnly, which means that the attempt to update the existing elements will not be made.

[![Push elements in Grasshopper](https://user-images.githubusercontent.com/26874773/79354045-2a242a80-7f3c-11ea-92b2-5ed66eb374e0.png)](https://user-images.githubusercontent.com/26874773/79354045-2a242a80-7f3c-11ea-92b2-5ed66eb374e0.png)

------

[![Push elements in Dynamo](https://user-images.githubusercontent.com/26874773/79354178-5cce2300-7f3c-11ea-92b9-e2f58487f2b4.png)](https://user-images.githubusercontent.com/26874773/79354178-5cce2300-7f3c-11ea-92b9-e2f58487f2b4.png)

### ModelInstances and DraftingInstances

[![Push elements in Grasshopper]()]()

------

[![Push elements in Dynamo]()]()


### Update
**Note:** Update is currently in prototype stage and might not always work as expected.

[![Push elements in Grasshopper]()]()

------

[![Push elements in Dynamo]()]()
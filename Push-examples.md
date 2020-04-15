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
`ModelInstances` can be used to push objects of types that are not natively supported by BHoM. A sample below shows how to apply this technique to mechanical ducts.

[![Push model instances in Grasshopper](https://user-images.githubusercontent.com/26874773/79354892-496f8780-7f3d-11ea-92c3-5b0d22929cbc.png)](https://user-images.githubusercontent.com/26874773/79354892-496f8780-7f3d-11ea-92c3-5b0d22929cbc.png)

------

[![Push model instances in Dynamo](https://user-images.githubusercontent.com/26874773/79354955-5e4c1b00-7f3d-11ea-9cb0-1ef89f0e5cba.png)](https://user-images.githubusercontent.com/26874773/79354955-5e4c1b00-7f3d-11ea-9cb0-1ef89f0e5cba.png)

Similar approach can be used to drafting instances: the next script generates a line load representation of family _Linear Loads_ and type _Load Label 2mm_ in view named _Load Plan Level 0_.

[![Push detail items in Grasshopper](https://user-images.githubusercontent.com/26874773/79354939-58eed080-7f3d-11ea-96cd-39c8e2302427.png)](https://user-images.githubusercontent.com/26874773/79354939-58eed080-7f3d-11ea-96cd-39c8e2302427.png)

------

[![Push detail items in Dynamo](https://user-images.githubusercontent.com/26874773/79354969-62783880-7f3d-11ea-9dba-033ab4081d3f.png)](https://user-images.githubusercontent.com/26874773/79354969-62783880-7f3d-11ea-9dba-033ab4081d3f.png)

If only the name is specified on definition of a model instance or drafting instance, it will be converted into a primitive (model line, detail line, filled region etc.):

[![Push detail lines in Grasshopper](https://user-images.githubusercontent.com/26874773/79354934-57250d00-7f3d-11ea-94fa-e336c56fba98.png)](https://user-images.githubusercontent.com/26874773/79354934-57250d00-7f3d-11ea-94fa-e336c56fba98.png)

------

[![Push detail lines in Dynamo](https://user-images.githubusercontent.com/26874773/79354961-61470b80-7f3d-11ea-8f53-f82beaf87fbb.png)](https://user-images.githubusercontent.com/26874773/79354961-61470b80-7f3d-11ea-8f53-f82beaf87fbb.png)

### Update
**Note:** Update is currently in prototype stage and might not always work as expected.

[![Push elements in Grasshopper]()]()

------

[![Push elements in Dynamo]()]()
**Note:** Before reading this page, it is recommended to have a look at [Using the BHoM](https://github.com/BHoM/documentation/wiki/Using-the-BHoM) section.

### Basics
Having the adapter successfully set up, one can start interacting with Revit. Similar to `Pull`, `Push` behaves like a standard Grasshopper component, so can be placed on canvas with a standard double left click action. The objects to be pushed need to be BHoM objects and should generally be one of the types supported by [BHoM conversion to Revit](Revit-BHoM-conversion#conversion-to-revit).

The example below shows a simple excercise of pushing a few sheets to Revit. There is a few details that might be worth noticing:
- `SetProperty` is a general use component that can set any property of a BHoM Object. If the object does not have a property under given name, the value is set to `CustomData`, which later [can be set to Revit element's parameter](Revit-BHoM-conversion#bhom-customdata-vs-revit-parameters). In large simplification, this is similar to _SetParameterByName_ component in Dynamo.
- Push will not run as long as it is not activated (`active == true`).

![Push in Grasshopper](https://user-images.githubusercontent.com/26874773/78931037-7a673c80-7aa5-11ea-9cb2-358d7a16bf7b.gif)

### Pushing elements
The example above

### ModelInstances and DraftingInstances

### Update
**Note:** Update is currently in prototype stage and might not always work as expected.
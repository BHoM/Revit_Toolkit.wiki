## Pushing New BHoM Objects

BHoM Push method and Revit Adapter is used to push elements from BHoM environment to Revit document. If Revit Adapter does not find matching BHoM Object and Revit Element then new Revit Element is created based on BHoM object.

The sample below [[Pushing TitleBlock.dyn](https://github.com/BHoM/samples/blob/master/Revit_Toolkit/Pushing%20BHoM%20Objects/Pushing%20TitleBlock.dyn)] shows how to create new TitleBlock instance on Sheet:

![Pushing TitleBlock On Sheet](https://github.com/BHoM/documentation/blob/master/wiki/images/Revit_Toolkit/Pushing%20BHoM%20Objects/PushingTitleBlockOnSheet_1.png)

```
RevitAdapter aRevitAdapter = new RevitAdapter(null, true);

string aFamilyName = "BHE_TitleBlocks_DrawingSheetA1";
string aFamilyTypeName = "BHE_TitleBlocks_DrawingSheetA1";
BH.oM.Geometry.Point aPoint = BH.Engine.Geometry.Create.Point(0, 0, 0);
string aViewName = "E02 - Electrical Detail";

BH.oM.Adapters.Revit.Elements.DraftingObject aDraftingObject = BH.Engine.Adapters.Revit.Create.DraftingObject(aFamilyName, aFamilyTypeName, aPoint, aViewName);

List<IBHoMObject> aIBHoMObjectList = aRevitAdapter.Push(new IObject[] {aDraftingObject }).Cast<IBHoMObject>().ToList();
```

## Updating Revit Elements

Big part of the information we want to manipulate in model is stored in Revit Parameters. Therefore parameters are the main scope of the update process.

To update parameters replace property in General settings shall be set to false. Otherwise Revit will remove existing item before pushing new BHoM Objects.

The following order is used to find matching element:
1. UniqueId of Element stored in CustomData of BHoMObject (Revit_id)
2. ElementId of Element stored in CustomData of BHoMObject (Revit_elementId)

Pinned elements will not be removed and Read-only parameters will not be updated.

![Updating TitleBlock Parameters](https://github.com/BHoM/documentation/blob/master/wiki/images/Revit_Toolkit/Pushing%20BHoM%20Objects/UpdatingTitleBlock_1.png)

The above script [[Updating TitleBlock Parameters.dyn](https://github.com/BHoM/samples/blob/master/Revit_Toolkit/Pushing%20BHoM%20Objects/Updating%20TitleBlock%20Parameters.dyn)] presents how to update parameter of existing TitleBlock

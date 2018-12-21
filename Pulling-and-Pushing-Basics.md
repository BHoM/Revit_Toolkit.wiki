## Introduction

To be able to allow communication between Revit and BHoM you need to allow access for BHoM Revit External Application. You can do it by clicking "Always Load" for following prompt:

![Security Warning](https://github.com/BHoM/documentation/blob/master/wiki/images/Revit_Toolkit/General/Security%20Warning.png)

If you do not allow for loading BHoM Revit External Application then Revit_Toolkit will be disconnected and it will not be possible to send/receive information from Revit.

General Rules:
1. To re-run script set active for RevitAdapter to false, run script, set active to true and re-run again
2. Revit_Toolkit can be used for Dynamo in Sandbox mode. In this case open Revit before starting Dynamo in sandbox mode
3. Dynamo: always run scripts in Manual mode

## Pulling Revit Elements

Pull method and Revit Adapter is used to pull elements from Revit to BHoM enviroment. Currently, pull method is limited to Revit objects which inherits from Adutodesk.Revit.DB.Element. If BHoM equivalent of Revit Element is not defined then Pull method will generate BHoM GenericObject, DraftingObject or BHoMObject:
1. Revit Element will be translated to GenericObject when its location can be traslated to BHoM (Point, Curve etc.) and Element is not view specific 
2. Revit Element will be translated to GenericObject when its location can be traslated to BHoM (Point, Curve etc.) and Element is view specific (example. Revit Annotation)
3. If condition 1 and 2 has not been met then Adapter converts Revit Element directly to BHoMObject

All user visible parameters available for Revit Element are saved under CustomData of BHoM object. There are couple of hard-coded parameters included in CustomData wich helps to manipulate and identify related Revit Element. There are following hard-coded parameters:
1. **Revit_id** - Id of Revit Adapter
2. **Revit_elementId** - Id of Revit Element (Element.Id.IntegerValue)
3. **Revit_worksetId** - Id of Workset where Revit Element belongs to (Element.WorksetId.IntegerValue)
4. **Revit_spaceId** - Id of Revit Space which encloses Revit Element. This CustomData parameter is also used to store information about bounding elements (if pulled from Revit EnergyAnalysisDetailModel Autodesk.Revit.DB.Analysis.EnergyAnalysisDetailModel) 
5. **Revit_adjacentSpaceId** - Id of Adjacent Revit Space (this information is included if pulled from Revit EnergyAnalysisDetailModel Autodesk.Revit.DB.Analysis.EnergyAnalysisDetailModel)
6. **Revit_familyName** - Family Name of Revit Element (stored in Revit Built-In parameter BuiltInParameter.ELEM_FAMILY_PARAM)
7. **Revit_familyTypeName** - Family Type Name of Revit Element (stored in Revit Built-In parameter BuiltInParameter.ELEM_TYPE_PARAM)
8. **Revit_categoryName** - Category name of Revit Element (stored in Revit Built-In parameter BuiltInParameter.ELEM_CATEGORY_PARAM)
7. **Revit_edges** - CustomData witch stores information about edges of Revit Element. Edges of Element are pulled when PullEdges parameter of FilterQuery provided to Pull method is set to true (more information: [Pull Edges](https://github.com/BHoM/Revit_Toolkit/wiki/Pulling-Revit-Elements#pull-edges))

## Pushing BHoM Objects
BHoM Push method and Revit Adapter is used to push elements from BHoM environment to Revit document.

Currently, there are two main processes when pushing BHoM Objects to Revit:
1. Create New - If Revit Adapter does not find matching BHoM Object and Revit Element then new Revit Element is created based on BHoM object.
2. Update or Replace - If Revit Adapter finds match between BHoM Object and Revit Element then default behaviour is to replace existing Revit Element. Therefore it will remove and then create new Revit Element based on BHoM object. Replace property in General Settings of Revit Adapter has to be set to false to force Revit to keep existing Element and update its parameters.

![Push BHoM Object](https://github.com/BHoM/documentation/blob/master/wiki/images/Revit_Toolkit/Pushing%20BHoM%20Objects/PushingBHoMObject._1.png)

Sample above [[Updating Parameters.dyn](https://github.com/BHoM/samples/blob/master/Revit_Toolkit/Pushing%20BHoM%20Objects/Updating%20Parameters.dyn)] shows how to update Width parameter of Revit Element with given ElementId.




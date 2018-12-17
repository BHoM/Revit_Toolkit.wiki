## Introduction

To be able to allow communication between Revit and BHoM you need to allow access for Cobra External Application. You can do it by clicking "Always Load" for following prompt:

![Security Warning](https://github.com/BHoM/documentation/blob/master/wiki/images/Revit_Toolkit/General/Security%20Warning.png)

If you do not allow for loading Cobra External Application then Revit_Toolkit will be disconnected and it will not be possible to send/receive information from Revit.

## Pulling Revit Elements

Pull method and Revit Adapter is used to pull elements from Revit to BHoM enviroment. Currently, pull method is limited to Revit objects which inherits from Adutodesk.Revit.DB.Element. If BHoM version of Revit element is not defined then Pull method will generate BHoM GenericObject, DraftingObject or BHoMObject:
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


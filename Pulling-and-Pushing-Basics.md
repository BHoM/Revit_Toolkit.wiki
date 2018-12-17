## Introduction

To be able to allow communication between Revit and BHoM you need to allow access for Cobra External Application. You can do it by clicking "Always Load" for following prompt:

![Security Warning](https://github.com/BHoM/documentation/blob/master/wiki/images/Revit_Toolkit/General/Security%20Warning.png)

If you do not allow for loading Cobra External Application then Revit_Toolkit will be disconnected and it will not be possible to send/receive information from Revit.

## Pulling Revit Elements

To pull elements from Revit to BHoM pull method and Revit Adapter is used. Currently, pull method is limited to Revit objects which inherits from Adutodesk.Revit.DB.Element object. If BHoM version of Revit element is not defined then Pull method will generate BHoM GenericObject, DraftingObject or BHoMObject:
1. Revit Element will be translated to GenericObject when its location can be traslated to BHoM (Point, Curve etc.) and Element is not view specific 
2. Revit Element will be translated to GenericObject when its location can be traslated to BHoM (Point, Curve etc.) and Element is view specific (example. Revit Annotation)
3. If condition 1 and 2 has not been met then Adapter converts Revit Element directly to BHoMObject

## Pushing BHoM Objects
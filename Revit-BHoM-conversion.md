Revit_Toolkit provides bi-directional conversion between Revit and BHoM. This conversion is an integral part of Push and Pull Adapter actions - besides simply translating Revit elements into BHoM objects, it ensures [correctness of the units](https://github.com/BHoM/documentation/wiki/BHoM-Units-conventions) and, in general, allows representing Revit objects outside of Revit context.

Sections below explain the practicalities of that process, while its code mechanics is discussed in [Code structure](Code-structure).

### Conversion to Revit
Conversion from BHoM to Revit is rather simple: the BHoM object is coming through `BH.UI.Revit.Engine.Convert.IToRevit`, which points it to the appropriate `ToRevit` method that creates an element in the active Revit document. Table below contains a list of BHoM types that can be converted, together with their relevant Revit types. As a general rule, analytical objects (of types that belong to namespaces `BH.oM.Structure` or `BH.oM.Environment`) are not allowed to be pushed to Revit - their physical equivalents (objects of types from `BH.oM.Physical` namespace) should be used instead.

| BHoM type      | Revit type     |
|----------------|----------------|
| X | Y |

### Conversion from Revit
Due to multidisciplinarity of both BHoM and Revit, 

### BHoM CustomData vs Revit Parameters

### Warning and error messages
It is likely that the adapter will generate warnings and errors on converts. This is related to the fact that each Revit object contains
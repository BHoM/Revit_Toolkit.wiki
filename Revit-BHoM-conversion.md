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
Each of the Revit elements and types has a range of parameters that define their characteristics. On convert these are matched with:
- property of the correspondent BHoM object - if the element's parameter name is matched with property of BHoM object's type via the [MapSettings]()
- key in BHoM object's `CustomData` - if the above does not apply

### Warning and error messages
It is likely that the adapter will generate warnings on converts. This is related to the fact that each Revit object consists of a multitude of information that often cannot be translated to BHoM one to one. It is important to read warning messages as they usually explain what issue has been found.

Error messages, on the other hand, usually mean that a serious issue occurred on convert: either the object has not been converted due to an error in the method, or the conversion method simply does not exist. Same as with warnings, error messages should provide detailed information about the problem.
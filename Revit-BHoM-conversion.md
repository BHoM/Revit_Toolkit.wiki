Revit_Toolkit provides bi-directional conversion between Revit and BHoM. This conversion is an integral part of Push and Pull Adapter actions - besides simply translating Revit elements into BHoM objects, it ensures [correctness of the units](https://github.com/BHoM/documentation/wiki/BHoM-Units-conventions) and, in general, allows representing Revit objects outside of Revit context.

Sections below explain the practicalities of that process, while its code mechanics is discussed in [Code structure](Code-structure).

### Conversion to Revit
Conversion from BHoM to Revit is rather simple: the BHoM object is coming through `BH.UI.Revit.Engine.Convert.IToRevit`, which points it to the appropriate `ToRevit` method that creates an element in the active Revit document. Table below contains a list of BHoM types that can be converted, together with their relevant Revit types. As a general rule, analytical objects (of types that belong to namespaces `BH.oM.Structure` or `BH.oM.Environment`) are not allowed to be pushed to Revit - their physical equivalents (objects of types from `BH.oM.Physical` namespace) should be used instead.

| BHoM type      | Revit type     |
|----------------|----------------|
| X | Y |

### Conversion from Revit
Due to multidisciplinarity of both BHoM and Revit, 

### ModelInstance, DraftingInstance and InstanceProperties
a

### Geometry conversion
The table below presents geometry conversion methods offered by Revit_Toolkit.

| Revit type      | Supported conversion direction | BHoM type     |
|----------------|:--------------:|----------------|
| `Autodesk.Revit.DB.XYZ` | < - > | `BH.oM.Geometry.Point` |
| `Autodesk.Revit.DB.XYZ` | < - > | `BH.oM.Geometry.Vector` |
| `Autodesk.Revit.DB.Plane` | < - > | `BH.oM.Geometry.CoordinateSystem.Cartesian` |
| `Autodesk.Revit.DB.Line` | < - > | `BH.oM.Geometry.Line` |
| `Autodesk.Revit.DB.Arc` | < - > | `BH.oM.Geometry.Arc` / `BH.oM.Geometry.Circle` |
| `Autodesk.Revit.DB.Ellipse` | < - > | `BH.oM.Geometry.Ellipse` |
| `Autodesk.Revit.DB.NurbSpline` | < - > | `BH.oM.Geometry.NurbsCurve` |
| `Autodesk.Revit.DB.HermiteSpline` |   - > | `BH.oM.Geometry.NurbsCurve` |
| `Autodesk.Revit.DB.Analysis.Polyloop` |  - > | `BH.oM.Geometry.Polyline` |
| `Autodesk.Revit.DB.PolyLine` |  - > | `BH.oM.Geometry.Polyline` |
| `Autodesk.Revit.DB.CurveLoop` | < - > | `BH.oM.Geometry.PolyCurve` |
| `Autodesk.Revit.DB.Solid` | < -  | `BH.oM.Geometry.ISurface` |
| `Autodesk.Revit.DB.Solid` | < -  | `BH.oM.Geometry.BoundaryRepresentation` |

In a special case where Revit requires an unbound curve (e.g. in case of floor outlines) closed BHoM curves are split in half to create a continuous loop consisting of two unbound Revit curves.

It is worth noting that pushing BHoM geometries directly to Revit is not allowed - they always need to be wrapped into some type of object (if are meant to be pushed as primitives, `ModelInstance` or `DraftingInstance` is recommended. Similarly, on pull, each geometrical Revit element will be wrapped into a non-primitive BHoM type.

### BHoM CustomData vs Revit Parameters
Each of the Revit elements and types has a range of parameters that define their characteristics. On convert these are matched with:
- property of the correspondent BHoM object - if the element's parameter name is matched with property of BHoM object's type via the [MapSettings]()
- key in BHoM object's `CustomData` - if the above does not apply

### Warning and error messages
It is likely that the adapter will generate warnings on converts. This is related to the fact that each Revit object consists of a multitude of information that often cannot be translated to BHoM one to one. It is important to read warning messages as they usually explain what issue has been found.

Error messages, on the other hand, usually mean that a serious issue occurred on convert: either the object has not been converted due to an error in the method, or the conversion method simply does not exist. Same as with warnings, error messages should provide detailed information about the problem.
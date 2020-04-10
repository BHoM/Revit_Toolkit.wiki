**Note:** Before reading this page, it is recommended to have a look at [Using the BHoM](https://github.com/BHoM/documentation/wiki/Using-the-BHoM) section.

### Basics
Having the adapter successfully set up, one can start interacting with Revit. `Pull` behaves like a standard Grasshopper component, so can be placed on canvas with a standard double left click action. Request, on the other hand, is a solely BHoM type, therefore it is easiest to invoke it with **Ctrl+Shift+B** menu, with an alternative of using `CreateObject` component (`CreateRequest` is currently on prototype stage and does not capture all Requests).

The example below shows a simple exercise of pulling all Revit elements that can be converted into BHoM `IFramingElements` (which capture both columns and framing). There is a few details that might be worth noticing:
- `FilterByBHoMType` expects a type and not an instance. In Revit language, the user is expected to provide a element type and not the element itself. Therefore, `CreateType` component is being used.
- `Explode` is a general use component that allows to quickly see all properties of any BHoM object. It is very useful and can be applied almost anywhere.
- Pull will not run as long as it is not activated (`active == true`).
- The pull component is turning orange indicating that it threw a [warning](Revit-BHoM-conversion#warning-and-error-messages). That is often acceptable, although should never be left unnoticed.

![Pull in Grasshopper](https://user-images.githubusercontent.com/26874773/78929093-1000cd00-7aa2-11ea-85c9-fc864cfa9832.gif)

### Pulling selection
One of the more practical ways to specify elements for pull is simply selecting them in Revit and using `FilterBySelection`.

![Pull selection in Grasshopper](https://user-images.githubusercontent.com/26874773/78938992-9376ea00-7ab3-11ea-9826-df4177714257.png)


### Complex requests

### Disciplines
As mentioned in [Conversion from Revit](Revit-BHoM-conversion#conversion-from-revit) section, depending on the discipline set in Action config, Revit elements can be converted to different BHoM objects. A vivid example of that is shown in the script below ([full size](https://user-images.githubusercontent.com/26874773/78989255-6a963980-7b33-11ea-92fd-699b7f336d25.png)). Revit walls are being converted to:
- `BH.oM.Physical.Elements.Wall` for Physical discipline
- `BH.oM.Structure.Elements.Panel` for Structural discipline
- `BH.oM.Environment.Elements.Panel` for Environmental discipline

![Pull disciplines in Grasshopper](https://user-images.githubusercontent.com/26874773/78989255-6a963980-7b33-11ea-92fd-699b7f336d25.png)


### Pulling energy analysis model
Energy analysis is a specific discipline that requires information about meta information (e.g. topology or building location) that is often not needed for other disciplines. Therefore `EnergyAnalysisModelRequest` in order to ease the process of pulling comprehensive data from Revit energy analysis model.

![Pull energy analysis model in Grasshopper](https://user-images.githubusercontent.com/26874773/78938834-3e3ad880-7ab3-11ea-8ced-591efa11efae.png)

### Pulling edges
A _hidden_ feature of action config: pulling any elements together with their edges as shown in Revit! In case below, of framing elements ([full size](https://user-images.githubusercontent.com/26874773/78990081-c661c200-7b35-11ea-905f-53d0933e852d.png)). Following [Conversion section](Revit-BHoM-conversion#bhom-customdata-vs-revit-parameters), the edges are stored in BHoM object's `CustomData` under _Revit_edges_ key - easiest way to retrieve it is to use `GetProperty` component, alternatively the object and its `CustomData` can be decomposed with `Explode`.

![Pull edges in Grasshopper](https://user-images.githubusercontent.com/26874773/78990081-c661c200-7b35-11ea-905f-53d0933e852d.png)
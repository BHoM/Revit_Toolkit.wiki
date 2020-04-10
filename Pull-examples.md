### Notes
- It is worth having a look at [Using the BHoM](https://github.com/BHoM/documentation/wiki/Using-the-BHoM) section and the rest of Revit_Toolkit Wiki before reading this page.
- All scripts are presented in both [Grasshopper](Pull-in-Grasshopper) and [Dynamo](Pull-in-Dynamo). All source files are available in [samples](https://github.com/BHoM/samples/tree/master/Revit_Toolkit).
- It is highly recommended to switch to **_Manual_** mode when working with Dynamo and BHoM.

### Pulling selection
One of the more practical ways to specify elements for pull is simply selecting them in Revit and using `FilterBySelection`.

[![Pull selection in Grasshopper](https://user-images.githubusercontent.com/26874773/78938992-9376ea00-7ab3-11ea-9826-df4177714257.png)](https://user-images.githubusercontent.com/26874773/78938992-9376ea00-7ab3-11ea-9826-df4177714257.png)

------

[![Pull selection in Dynamo](https://user-images.githubusercontent.com/26874773/78939518-97573c00-7ab4-11ea-9c68-78eacb99fb0f.png)](https://user-images.githubusercontent.com/26874773/78939518-97573c00-7ab4-11ea-9c68-78eacb99fb0f.png)

### Complex requests

### Disciplines
As mentioned in [Conversion from Revit](Revit-BHoM-conversion#conversion-from-revit) section, depending on the discipline set in Action config, Revit elements can be converted to different BHoM objects. A vivid example of that is shown in the script below. Revit walls are being converted to:
- `BH.oM.Physical.Elements.Wall` for Physical discipline
- `BH.oM.Structure.Elements.Panel` for Structural discipline
- `BH.oM.Environment.Elements.Panel` for Environmental discipline

[![Pull disciplines in Grasshopper](https://user-images.githubusercontent.com/26874773/78989255-6a963980-7b33-11ea-92fd-699b7f336d25.png)](https://user-images.githubusercontent.com/26874773/78989255-6a963980-7b33-11ea-92fd-699b7f336d25.png)

------

### Pulling energy analysis model
Energy analysis is a specific discipline that requires information about meta information (e.g. topology or building location) that is often not needed for other disciplines. Therefore `EnergyAnalysisModelRequest` in order to ease the process of pulling comprehensive data from Revit energy analysis model.

[![Pull energy analysis model in Grasshopper](https://user-images.githubusercontent.com/26874773/78938834-3e3ad880-7ab3-11ea-8ced-591efa11efae.png)](https://user-images.githubusercontent.com/26874773/78938834-3e3ad880-7ab3-11ea-8ced-591efa11efae.png)

------

[![Pull energy analysis model in Dynamo](https://user-images.githubusercontent.com/26874773/78939418-62e38000-7ab4-11ea-8c06-4bd4a4fda865.png)](https://user-images.githubusercontent.com/26874773/78939418-62e38000-7ab4-11ea-8c06-4bd4a4fda865.png)

### Pulling edges
A _hidden_ feature of action config: pulling any elements together with their edges as shown in Revit! In case below, of framing elements. Following [Conversion section](Revit-BHoM-conversion#bhom-customdata-vs-revit-parameters), the edges are stored in BHoM object's `CustomData` under _Revit_edges_ key - easiest way to retrieve it is to use `GetProperty` component (only in Grasshopper), alternatively the object and its `CustomData` can be decomposed with `Explode`.

[![Pull edges in Grasshopper](https://user-images.githubusercontent.com/26874773/78990081-c661c200-7b35-11ea-905f-53d0933e852d.png)](https://user-images.githubusercontent.com/26874773/78990081-c661c200-7b35-11ea-905f-53d0933e852d.png)

------

[![Pull edges in Dynamo](https://user-images.githubusercontent.com/26874773/78939239-10a25f00-7ab4-11ea-80f5-2e36ec36b7cb.png)](https://user-images.githubusercontent.com/26874773/78939239-10a25f00-7ab4-11ea-80f5-2e36ec36b7cb.png)
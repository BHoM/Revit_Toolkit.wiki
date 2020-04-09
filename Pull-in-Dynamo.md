**Note:** It is highly recommended to switch to **_Manual_** mode when working with Dynamo and BHoM. Besides that, it is worth having a look at [Using the BHoM](https://github.com/BHoM/documentation/wiki/Using-the-BHoM) section before reading this page.

### Basics
Having the adapter successfully set up, one can start interacting with Revit. It is a good . `Pull` behaves like a standard Dynamo component, so can be placed on canvas with a right click action (or by selection from side menu). Request, on the other hand, is a solely BHoM type, therefore it requires using `CreateObject` component (`CreateRequest` is currently on prototype stage and does not capture all Requests).

The example below shows a simple exercise of pulling all Revit elements that can be converted into BHoM `IFramingElements` (which capture both columns and framing). There is a few details that might be worth noticing:
- `FilterByBHoMType` expects a type and not an instance. In Revit language, the user is expected to provide a element type and not the element itself. Therefore, `CreateType` component is being used.
- `Explode` is a general use component that allows to quickly see all properties of any BHoM object. It is very useful and can be applied almost anywhere.
- Pull will not run as long as it is not activated (`active == true`).
- The pull component is turning orange indicating that it threw a [warning](Revit-BHoM-conversion#warning-and-error-messages). This is often acceptable, although should never be left unnoticed.

![Pull in Dynamo](https://user-images.githubusercontent.com/26874773/78930661-c6fe4800-7aa4-11ea-903d-a4beef57bb37.gif)

### Pulling selection
One of the more practical ways to specify elements for pull is simply selecting them in Revit and using `FilterBySelection`.

![Pull selection in Dynamo](https://user-images.githubusercontent.com/26874773/78939518-97573c00-7ab4-11ea-9c68-78eacb99fb0f.png)


### Complex requests

### Disciplines

### Pulling energy analysis model
Energy analysis is a specific discipline that requires information about meta information (e.g. topology or building location) that is often not needed for other disciplines. Therefore `EnergyAnalysisModelRequest` in order to ease the process of pulling comprehensive data from Revit energy analysis model.

![Pull energy analysis model in Dynamo](https://user-images.githubusercontent.com/26874773/78939418-62e38000-7ab4-11ea-8c06-4bd4a4fda865.png)

### Pulling edges
A _hidden_ feature of action config: pulling any elements together with their edges as shown in Revit! In case below, of structural foundations.
![Pull edges in Dynamo](https://user-images.githubusercontent.com/26874773/78939239-10a25f00-7ab4-11ea-80f5-2e36ec36b7cb.png)


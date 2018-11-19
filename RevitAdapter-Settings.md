## Revit Adapter
```
[Adapter -> Adapter] Revit -> revitAdapter
```
RevitAdapter Node allows to provide two inputs:
* revitSettings
* active

## Revit Settings
```
[oM -> BHoMObj] Adapters -> Settings -> revitSettings
```

Revit Settings allows to determine behaviour of Pull and Push method for Revit_Toolkit. RevitSettings are grouped into following items:
* connectionSettings
* familyLoadSettings
* generalSettings

## Connection Settings
```
[oM -> BHoMObj] Adapters -> Settings -> connectionSettings
```
Connection settings define the way how Revit_Adapter will be connecting with Revit. You can determine here such parameters as:
* Push Port - Port data will be pushed through to Revit
* Pull Port - Port data will be pulled through to Revit_Adapter
* Max Minutes To Wait - Time interval Revit_Adapter will be waiting for Revit to response for push/pull request

## Family Load Settings
```
[oM -> BHoMObj] Adapters -> Settings -> familyLoadSettings
```
Family Load Settings determine the behaviour of Revit for the situation where the specific family or family type which describe BHoM object is not available in the model. You can specify here following parameters:
* Family Library - determine where Revit_Adapter will be looking for missing families. Family Library allows user to specify directory or path to be looked for.
* Overwrite Family - this parameter determine if family will be overridden when family type not exists in the model and will be loaded to the model from provided Family Library.
* Overwrite Parameters Values - this parameter determine behaviour of Revit_Adapter when new family type added but some of the types of the same family already exists and have different parameter values. 

## General Settings
```
[oM -> BHoMObj] Adapters -> Settings -> generalSettings
```

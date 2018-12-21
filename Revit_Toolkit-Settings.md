## Revit Adapter

**_[Adapter -> CreateAdapter] Revit -> revitAdapter_**

RevitAdapter Node allows to provide two inputs:
* revitSettings
* active

## Revit Settings

**_[oM -> CreateObject] Adapters -> Settings -> revitSettings_**


Revit Settings allows to determine behaviour of Pull and Push method for Revit_Toolkit. RevitSettings are grouped into following items:
* connectionSettings
* familyLoadSettings
* generalSettings

Changing RevitSettings assigned to RevitAdapter:
![RevitSettings](https://github.com/BHoM/documentation/blob/master/wiki/images/Revit_Toolkit/Revit_Toolkit%20Settings/RevitSettings_1.png)

## Connection Settings

**_[oM -> CreateObject] Adapters -> Settings -> connectionSettings_**

Connection settings define the way how Revit_Adapter will be connecting with Revit. You can determine here such parameters as:
* Push Port - Port data will be pushed through to Revit
* Pull Port - Port data will be pulled through to Revit_Adapter
* Max Minutes To Wait - Time interval Revit_Adapter will be waiting for Revit to response for push/pull request

## Family Load Settings

**_[oM -> CreateObject] Adapters -> Settings -> familyLoadSettings_**

Family Load Settings determine the behaviour of Revit for the situation where the specific family or family type which describe BHoM object is not available in the model. You can specify here following parameters:
* Family Library - determine where Revit_Adapter will be looking for missing families. Family Library allows user to specify directory or path to be looked for.
* Overwrite Family - this parameter determine if family will be overridden when family type not exists in the model and will be loaded to the model from provided Family Library.
* Overwrite Parameters Values - this parameter determine behaviour of Revit_Adapter when new family type added but some of the types of the same family already exists and have different parameter values. 

## General Settings

**_[oM -> CreateObject] Adapters -> Settings -> generalSettings_**

This class controls general settings of Revit_Adapter such as:
* Default Discipline - Default discipline Revit elements will be converted to. This parameter is relevant in situations when discipline could not be determine in obvious way. It controls behaviour of pull method form the model when using some of the queries such as ActiveWorksetFilterQuery or SelectionFilterQuery and elements could be covered to more than one disciple example: Revit wall can be converted to BHoM StructuralPanel (Structural discipline) or BHoM BuildingElement (Environmental discipline). There are Filter Queries which explicitly determine discipline of pulled Revit elements and default discipline parameter is omitted in this case example: FilterQuery where as input BHoM StructuralPanel type provided.
* Replace - Determine behaviour of Revit_Adpter in case of situations when pushed BHoM Objects match existing Revit elements in model. If parameter replace set to false then Revit_Adapter will update parameters Revit ELement to match BHoM Object and update location of element (if possible and the behaviour implemented in convert method of type).
* Tags Parameter Name - Name of Revit parameter where value of BHObject.Tags will be pulled/pushed for given BHoMObjects and Revit elements

### Drafting Objects
```
[oM -> CreateObject] oM-> Adapters -> Revit -> Elements -> DraftingObject
```
Drafting Objects are used to exchange information between view specific (usually 2D) Revit Elements and BHoM Objects. The following Revit elements are considered as view specific:
* Generic Annotation
* Detail Components

![Create Drafting Object](https://github.com/BHoM/documentation/blob/master/wiki/images/Revit_Toolkit/Revit_Toolkit%20Specific%20Objects/DraftingObject_1.png)
Sample above [[DraftingObject - Create Instance.dyn](https://github.com/BHoM/samples/blob/master/Revit_Toolkit/Revit_Toolkit%20Specific%20Objects/DraftingObject%20-%20Create%20Instance.dyn)] creates Detail Item symbol on Drafting view called Schematic

### Generic Objects
```
[oM -> CreateObject] oM-> Adapters -> Revit -> Elements -> GenericObject
```
Generic object are all the Revit elements which contains 3D geometry and are not fully defined in BH.oM namespace. The generic objects include, but not limited to:
* Mechanical Equipment
* Electrical Equipment
* Lighting Fixtures
* Security Devices

![Create Generic Object](https://github.com/BHoM/documentation/blob/master/wiki/images/Revit_Toolkit/Revit_Toolkit%20Specific%20Objects/GenericObject_1.png)
Sample above creates Mechanical Equipment family in the model

### Sheets
```
[oM -> CreateObject] oM-> Adapters -> Revit -> Elements -> Sheet
```
Sheets are used to exchange information between Revit Sheets Elements and BHoM Objects.

![Create Sheet](https://github.com/BHoM/documentation/blob/master/wiki/images/Revit_Toolkit/Revit_Toolkit%20Specific%20Objects/Sheet_1.png)

Sample above creates new A01 Schematic sheet

![Read Sheet Names](https://github.com/BHoM/documentation/blob/master/wiki/images/Revit_Toolkit/Revit_Toolkit%20Specific%20Objects/Sheet_2.png)

Sample above [[Sheet - Get Sheet Names.dyn](https://github.com/BHoM/samples/blob/master/Revit_Toolkit/Revit_Toolkit%20Specific%20Objects/Sheet%20-%20Get%20Sheet%20Names.dyn)] lists names of all sheets available in project.

### View Plans
```
[oM -> CreateObject] oM-> Adapters -> Revit -> Elements -> ViewPlan
```
View Plans are used to exchange information between Revit View Plan Elements and BHoM Objects.

![Pull ViewPlan Parameter](https://github.com/BHoM/documentation/blob/master/wiki/images/Revit_Toolkit/Revit_Toolkit%20Specific%20Objects/ViewPlan_1.png)

Sample above [[ViewPlan - Pull Parameter.dyn](https://github.com/BHoM/samples/blob/master/Revit_Toolkit/Revit_Toolkit%20Specific%20Objects/ViewPlan%20-%20Pull%20Parameter.dyn)] lists BHE_View Group parameter value of all View Plans in project.

### Viewports
```
[oM -> CreateObject] oM-> Adapters -> Revit -> Elements -> Viewport
```
Viewports are used to exchange information between Revit Viewport placed on sheet and BHoM Objects.

![Create Viewport](https://github.com/BHoM/documentation/blob/master/wiki/images/Revit_Toolkit/Revit_Toolkit%20Specific%20Objects/Viewport_1.png)

Sample above creates sheet and place viewport on it.

### Family Libraries
```
[oM -> CreateObject] oM-> Adapters -> Revit -> Generic -> FamilyLibrary
```
FamilyLibrary is responsible for loading missing Family Symbols to the project. You can specify directories and files from where Revit_Toolkit push request will load family if not exists in the project. 

![Family Library Script](https://github.com/BHoM/documentation/blob/master/wiki/images/Revit_Toolkit/Revit_Toolkit%20Specific%20Objects/FamilyLibrary_1.png)
Pushing new family Instance to the model [[FamilyLibrary - Load and Create Family Instance in Project.dyn](https://github.com/BHoM/samples/blob/master/Revit_Toolkit/Revit_Toolkit%20Specific%20Objects/FamilyLibrary%20-%20Load%20and%20Create%20Family%20Instance%20in%20Project.dyn)]. Family will be placed at point (0,5,0). If provided symbol (BHE_MechanicalEquipment_AHUPlant_AHUSupplyOnly : AHU Supply Only) does not exists then provided folder directory will be looked through. 

Following order will be considered when seeking Family Symbol for loadable family:
1. Families already loaded into the project
2. Family Symbols found in Family Library provided

If symbol does not exists in project and Family Library then: 
1. If project contains family with the same name then RevitAdapter will copy and rename first existing symbol of project Family
2. If project does not contain family with the same name but Family Library does then RevitAdapter will load first available symbol from Family Libarary and then rename it to match Push request  

### Revit File Previews
```
[oM -> CreateObject] oM-> Adapters -> Revit -> Generic -> RevitFilePreview
```
Revit File Preview can be used to preview information about Revit files such as Family (*.rfa) or project (*.rvt) to view basic file information saved in metadata. You do not need to run Revit in background to get access to this information.

![RevitFilePreview - Read Data](https://github.com/BHoM/documentation/blob/master/wiki/images/Revit_Toolkit/Revit_Toolkit%20Specific%20Objects/RevitFilePreview_1.png)

Script above [[RevitFilePreview - Read Data.dyn](https://github.com/BHoM/samples/blob/master/Revit_Toolkit/Revit_Toolkit%20Specific%20Objects/RevitFilePreview%20-%20Read%20Data.dyn)] reads OmniClass number, Category name and Family types names from Mechanical Equipment families saved in specific directory.

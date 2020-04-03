**Important:** this feature is a prototype and may not work as expected.

`FamilyLibrary` is responsible for loading missing Family Symbols to the project. You can specify directories and files from where Revit_Toolkit push request will load family if not exists in the project. 

![Family Library Script](https://github.com/BHoM/documentation/blob/master/wiki/images/Revit_Toolkit/Revit_Toolkit%20Specific%20Objects/FamilyLibrary_1.png)
Pushing new family Instance to the model [[FamilyLibrary - Load and Create Family Instance in Project.dyn](https://github.com/BHoM/samples/blob/master/Revit_Toolkit/Revit_Toolkit%20Specific%20Objects/FamilyLibrary%20-%20Load%20and%20Create%20Family%20Instance%20in%20Project.dyn)]. Family will be placed at point (0,5,0). If provided symbol (BHE_MechanicalEquipment_AHUPlant_AHUSupplyOnly : AHU Supply Only) does not exists then provided folder directory will be looked through. 

Following order will be considered when seeking Family Symbol for loadable family:
1. Families already loaded into the project
2. Family Symbols found in Family Library provided

If symbol does not exists in project and Family Library then: 
1. If project contains family with the same name then RevitAdapter will copy and rename first existing symbol of project Family
2. If project does not contain family with the same name but Family Library does then RevitAdapter will load first available symbol from Family Libarary and then rename it to match Push request  
**Important:** this feature is a prototype and may not work as expected.

`FamilyLibrary` is responsible for loading missing Family Symbols to the project. You can specify directories and files from where Revit_Toolkit push request will load family if not exists in the project.

Following order will be considered when seeking Family Symbol for loadable family:
1. Families already loaded into the project
2. Family Symbols found in Family Library provided

If symbol does not exists in project and Family Library then: 
1. If project contains family with the same name then RevitAdapter will copy and rename first existing symbol of project Family.
2. If project does not contain family with the same name but Family Library does then RevitAdapter will load first available symbol from Family Libarary and then rename it to match Push object.

![Family Library Script](https://github.com/BHoM/documentation/blob/master/wiki/images/Revit_Toolkit/Revit_Toolkit%20Specific%20Objects/FamilyLibrary_1.png)

In the script above, a family instance will be placed at point (0, 5, 0). If provided symbol (_BHE_MechanicalEquipment_AHUPlant_AHUSupplyOnly : AHU Supply Only_) does not exist then provided directory will be looked through. 
You can pull Revit elements from model by using BHoM "general" Queries such as FilterQuery or Revit specific Filter Queries.

Use Adapter Query node to access all available filter queries. Right click on node and got to Select methods -> DataManipulation -> Filter Query when Adapter Query node placed on workspace.

**_[Adapter -> CreateQuery] DataManipulation -> FilterQuery_**


## BHoM Queries
### FilterQuery
**_[Adapter -> CreateQuery] DataManipulation -> FilterQuery -> FilterQuery_**

You can pull some of the Revit elements by providing BHoM Type for FilterQuery:

## Revit Specific BHoM Filter Queries
Following Revit_Toolkit specific filters can be used to pull Revit Elements:
* ActiveWorksetFilterQuery
* CategoryFilterQuery
* FamilyFilterQuery
* LogicalAndFilterQuery
* LogicalOrFilterQuery
* OpenWorksetsFilterQuery
* SelectionFilterQuery
* SelectionSetFilterQuery
* SpaceFilterQuery
* TypeNameFilterQuery
* ViewTemplateFilterQuery
* WorksetFilterQuery

### ActiveWorksetFilterQuery

**_[Adapter -> CreateQuery] DataManipulation -> FilterQuery -> ActiveWorksetFilterQuery_**
 
ActiveWorksetFilterQuery allows to pull Revit Elements from Active Revit Workset

![ActiveWorksetFilterQuery](https://github.com/BHoM/documentation/blob/master/wiki/images/Revit_Toolkit/Pulling%20Revit%20Elements/ActiveWorksetFilterQuery_1.png)
Sample above [[FilterQuery - ActiveWorksetFilterQuery.dyn](https://github.com/BHoM/samples/blob/master/Revit_Toolkit/Pulling%20Revit%20Elements/FilterQuery%20-%20ActiveWorksetFilterQuery.dyn)] demonstrates how to pull all Revit Walls from Active Workset and convert it to BHoM Enviromental Objects.

```
BH.oM.Adapters.Revit.Settings.GeneralSettings aGeneralSettings = BH.Engine.Adapters.Revit.Create.GeneralSettings(BH.oM.Adapters.Revit.Enums.Discipline.Environmental);

RevitAdapter aRevitAdapter = new RevitAdapter(BH.Engine.Adapters.Revit.Create.RevitSettings(null,null, aGeneralSettings), true);

FilterQuery aFilterQuery_1 = BH.Engine.Adapters.Revit.Create.ActiveWorksetFilterQuery();
FilterQuery aFilterQuery_2 = BH.Engine.Adapters.Revit.Create.TypeNameFilterQuery("Wall");

List<IBHoMObject> aIBHoMObjectList = aRevitAdapter.Pull(BH.Engine.Adapters.Revit.Create.LogicalAndFilterQuery(aFilterQuery_1, aFilterQuery_2)).Cast<IBHoMObject>().ToList();
```
### CategoryFilterQuery
**_[Adapter -> CreateQuery] DataManipulation -> FilterQuery -> CategoryFilterQuery_**
 
CategoryFilterQuery allows to pull Revit Elements by providing name of Revit Category.

Category name input can be determined using Revit Interface by selecting element and looking at its properties.

![CategoryFilterQuery](https://github.com/BHoM/documentation/blob/master/wiki/images/Revit_Toolkit/Pulling%20Revit%20Elements/CategoryFilterQuery_1.png)

Script above [[FilterQuery - CategoryFilterQuery.dyn](https://github.com/BHoM/samples/blob/master/Revit_Toolkit/Pulling%20Revit%20Elements/FilterQuery%20-%20CategoryFilterQuery.dyn)] shows how to pull all selected Windows from Revit model and convert it to Environmental elements (BuilidngElement)

### FamilyFilterQuery
**_[Adapter -> CreateQuery] DataManipulation -> FilterQuery -> FamilyFilterQuery_**

FamilyFilterQuery allows to pull Revit Elements by given Family name and Family Type name. You have to provide at least one input to this query otherwise no elements will be pulled. You can pull Loadable Families and System Families using this node.

You can use Revit interface to check required inputs for FamilyFilterQuery. Family Name and Family Type Name can be found under Type Properties. In this case, System Families prefix "System Family:" shall be omitted for Family name input.

![FamilyFilterQuery](https://github.com/BHoM/documentation/blob/master/wiki/images/Revit_Toolkit/Pulling%20Revit%20Elements/FamilyFilterQuery_1.png)
Script above [[FilterQuery - FamilyFilterQuery.dyn](https://github.com/BHoM/samples/blob/master/Revit_Toolkit/Pulling%20Revit%20Elements/FilterQuery%20-%20FamilyFilterQuery.dyn)] pulls all elements with given family type name and collects information from System Name parameter.

### Logical Filter Queries
**_[Adapter -> CreateQuery] DataManipulation -> FilterQuery -> LogicalAndFilterQuery_**

**_[Adapter -> CreateQuery] DataManipulation -> FilterQuery -> LogicalOrFilterQuery_**   

There are two logical filter queries which allows to combine multiple filter queries:
* LogicalAndFilterQuery - combines filter queries by logical and operator. All separate queries have to be fulfilled to pull specific Revit element.
* LogicalOrFilterQuery - combines filter queries by logical or operator. At least one filter query have to be fulfilled to pull specific Revit element.

![LogicalOrFilterQuery](https://github.com/BHoM/documentation/blob/master/wiki/images/Revit_Toolkit/Pulling%20Revit%20Elements/LogicalOrFilterQuery_1.png)

Above script [[FilterQuery - LogicalOrFilterQuery.dyn](https://github.com/BHoM/samples/blob/master/Revit_Toolkit/Pulling%20Revit%20Elements/FilterQuery%20-%20LogicalOrFilterQuery.dyn)] combines three separate Family Filter Queries into one logical Query so BoMObjects pulled from Revit have to meet following criteria **A or B or C**:
1. Family Name has to be equal to Rectangular Duct **(A)** or,
2. Family Name has to be equal Round Duct and Family Type name equal to BHE_Ducts_PVC_Round / Tap **(B)** or,
3. Family Name has to be equal Round Duct and Family Type name equal BHE_Ducts_Galvanised_Pressed Bend / Spigot **(C)**

![LogicalAndFilterQuery](https://github.com/BHoM/documentation/blob/master/wiki/images/Revit_Toolkit/Pulling%20Revit%20Elements/LogicalAndFilterQuery_1.png)

Above script [[FilterQuery - LogicalAndFilterQuery.dyn](https://github.com/BHoM/samples/blob/master/Revit_Toolkit/Pulling%20Revit%20Elements/FilterQuery%20-%20LogicalAndFilterQuery.dyn)] combines three filter queries **(A and B) or C**:
1. Logical And Filter Query which combines: Category Filter Query (Category Name has to be equal to Duct Fittings) **(A)** and Family Filter Query (FamilyTypeName equals Galvanised) **(B)** or,
2. Family Filter Query (Family Name equals Rectagular Duct and Familt Type Name equals BHE_Ducts_Galvanised_Reducing Bend / Shoe) **(C)**

### OpenWorksetsFilterQuery
**_[Adapter -> CreateQuery] DataManipulation -> FilterQuery -> OpenWorksetsFilterQuery_**

OpenWorksetsFilterQuery allows for pulling Revit elements which are assigned to currently open worksets.

![OpenWorksetsFilterQuery](https://github.com/BHoM/documentation/blob/master/wiki/images/Revit_Toolkit/Pulling%20Revit%20Elements/OpenWorksetsFilterQuery_1.png) 

This sample shows how to pull all Winodws from worksets which are currently open.

### SelectionFilterQuery
**_[Adapter -> CreateQuery] DataManipulation -> FilterQuery -> SelectionFilterQuery_**

SelectionFilterQuery allows you to pull specific Revit Elements by:
* Elements selected in Revit interface
* Provided ElementIds of Revit elements. One of the ways to get ElementId from Revit model is by selecting element and using "IDs of Selection" tool. 
* Provided UniqueIds of Revit elements

![SelectionFilterQuery](https://github.com/BHoM/documentation/blob/master/wiki/images/Revit_Toolkit/Pulling%20Revit%20Elements/SelectionFilterQuery_1.png)

Above script combines three separate Family Filter Queries into one logical Query so BoMObjects pulled from Revit have to meet following criteria **A or B or C**:
1. Element has to be selected **(A)** or,
2. Element Id has to be equal to 1250770 or 1252531 **(B)** or,
3. Element UniqueId has to be equal to 00496ec7-5dfc-47be-b15a-c76aeba9d3be-001315cf **(C)**

```
RevitAdapter aRevitAdapter = new RevitAdapter(null, true);

FilterQuery aFilterQuery_1 = BH.Engine.Adapters.Revit.Create.SelectionFilterQuery();
FilterQuery aFilterQuery_2 = BH.Engine.Adapters.Revit.Create.SelectionFilterQuery(new int[] { 1250770, 1252531 });
FilterQuery aFilterQuery_3 = BH.Engine.Adapters.Revit.Create.TypeNameFilterQuery("00496ec7-5dfc-47be-b15a-c76aeba9d3be-001315cf");

FilterQuery aFilterQuery = BH.Engine.Adapters.Revit.Create.LogicalOrFilterQuery(new FilterQuery[] { aFilterQuery_1, aFilterQuery_2, aFilterQuery_3 });

List<IBHoMObject> aIBHoMObjectList = aRevitAdapter.Pull(aFilterQuery).Cast<IBHoMObject>().ToList();
```

### SelectionSetFilterQuery
**_[Adapter -> CreateQuery] DataManipulation -> FilterQuery -> SelectionSetFilterQuery_**

SelectionSetFilterQuery allows to pull Revit Elements saved in specific Revit Selection Filter. Provide Selection Filter name to pull elements using this query.

Selection Set can be defined via Revit UI (Save Selection, Load Selection, Edit Selection buttons):
![Revit Edit Filter](https://github.com/BHoM/documentation/blob/master/wiki/images/Revit_Toolkit/Pulling%20Revit%20Elements/RevitEditFilters_1.PNG)

Script below pulls elements saved in two separate selection sets:
![SelectionSetFilterQuery](https://github.com/BHoM/documentation/blob/master/wiki/images/Revit_Toolkit/Pulling%20Revit%20Elements/SelectionSetFilterQuery_1.png)

### SpaceFilterQuery
**_[Adapter -> CreateQuery] DataManipulation -> FilterQuery -> SpaceFilterQuery_**

SpaceFilterQuery allows you to pull all Revit Spaces from model. Provide pullEdges input for the query to determine if edges of the spaces shall be provided or not.

![SpaceFilterQuery](https://github.com/BHoM/documentation/blob/master/wiki/images/Revit_Toolkit/Pulling%20Revit%20Elements/SpaceFilterQuery_1.png)

Above script shows how to pull edges of all spaces in the model. 

### TypeNameFilterQuery
**_[Adapter -> CreateQuery] DataManipulation -> FilterQuery -> TypeNameFilterQuery_**

TypeNameFilterQuery allows to pull Revit Elements by providing Revit class name of elements. Class name has to inherit from Element and be defined within Autodesk.Revit.DB namespace.

![TypeNameFilterQuery](https://github.com/BHoM/documentation/blob/master/wiki/images/Revit_Toolkit/Pulling%20Revit%20Elements/TypeNameFilterQuery_1.png)

Script above [[FilterQuery - TypeNameFilterQuery.dyn](https://github.com/BHoM/samples/blob/master/Revit_Toolkit/Pulling%20Revit%20Elements/FilterQuery%20-%20TypeNameFilterQuery.dyn)] shows how to pull information from selected instances of Revit TextNote class. 

### ViewTemplateFilterQuery
**_[Adapter -> CreateQuery] DataManipulation -> FilterQuery -> ViewTemplateFilterQuery_**

ViewTemplateFilterQuery allows to pull Revit View Templates. You can pull all View Templates or View Template with given name.

![ViewTemplateFilterQuery](https://github.com/BHoM/documentation/blob/master/wiki/images/Revit_Toolkit/Pulling%20Revit%20Elements/ViewTemplateFilterQuery_1.png)

Script above shows how to pull parameter value from specific View Template.

### WorksetFilterQuery
**_[Adapter -> CreateQuery] DataManipulation -> FilterQuery -> WorksetFilterQuery_**

WorksetFilterQuery allows to pull Revit elements from given worksets. Provide worksets names to pull elements using this query.

![WorksetFilterQuery](https://github.com/BHoM/documentation/blob/master/wiki/images/Revit_Toolkit/Pulling%20Revit%20Elements/WorksetFilterQuery_1.png)

Script above [[FilterQuery - WorksetFilterQuery.dyn](https://github.com/BHoM/samples/blob/master/Revit_Toolkit/Pulling%20Revit%20Elements/FilterQuery%20-%20WorksetFilterQuery.dyn)] pulls all Revit MEPCurve instances (pipes and ducts) from workset called MEP.

## Additional Properties for Filter Queries
You can setup some additional parameters to determine behaviour of the pull method:
* Pull Edges
* Default Discipline

### Pull Edges
**_[Engine -> Modify] Adapters -> SetPullEdges_**

**_[Engine -> Query] Adapters -> PullEdges_**
 
Pull Edges property allows to specify if edges of the Revit elements shall be pulled to BHoM object. The edges will be pulled only from elements which have 3D geometry. Edges will be stored in CustomData of BHoM object under "Revit_Edges" parameter.

![Pull Edges](https://github.com/BHoM/documentation/blob/master/wiki/images/Revit_Toolkit/Pulling%20Revit%20Elements/PullEdges_1.png)

Above script [[FilterQuery - Pull Edges.dyn](https://github.com/BHoM/samples/blob/master/Revit_Toolkit/Pulling%20Revit%20Elements/FilterQuery%20-%20Pull%20Edges.dyn)] demonstrates how to pull edges geometry from all ducts and pipes in the model.

### Default Discipline
**_[Engine -> Modify] Adapters -> SetDefaultDiscipline
[Engine -> Query] Adapters -> DefaultDiscipline_**

You can specify different Discipline for each Filter Query. This allows to to pull bunch of objects which belongs to different disciplines via one pull request.  

![Dafault Discipline](https://github.com/BHoM/documentation/blob/master/wiki/images/Revit_Toolkit/Pulling%20Revit%20Elements/DefaultDiscipline_1.png)

Sample above [[FilterQuery - Default Discipine.dyn](https://github.com/BHoM/samples/blob/master/Revit_Toolkit/Pulling%20Revit%20Elements/FilterQuery%20-%20Default%20Discipine.dyn)] demonstrates how to use Default Discipline property. Scripts pulls all walls from the model as Environmental BHoM objects and Floors and Structural BHoM objects.
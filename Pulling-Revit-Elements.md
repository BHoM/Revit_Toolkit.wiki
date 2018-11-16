You can pull Revit elements from model by using BHoM "general" Queries such as FilterQuery or Revit specific Filter Queries.

Use Adapter Query node to access all available filter queries. Right click on node and got to Select methods -> DataManipulation -> Filter Query when Adapter Query node placed on workspace.
```
DataManipulation -> FilterQuery
``` 

## BHoM Queries
### FilterQuery
```
DataManipulation -> FilterQuery -> FilterQuery
``` 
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
* TypeNameFilterQuery
* ViewTemplateFilterQuery
* WorksetFilterQuery

### ActiveWorksetFilterQuery
```
DataManipulation -> FilterQuery -> ActiveWorksetFilterQuery
``` 
ActiveWorksetFilterQuery allows to pull Revit Elements from Active Revit Workset

### CategoryFilterQuery
```
DataManipulation -> FilterQuery -> CategoryFilterQuery
``` 
CategoryFilterQuery allows to pull Revit Elements by providing name of Revit Category.

Category name input can be determined using Revit Interface by selecting element and looking at its properties. 

### FamilyFilterQuery
```
DataManipulation -> FilterQuery -> FamilyFilterQuery
``` 
FamilyFilterQuery allows to pull Revit Elements by given Family name and Family Type name. You have to provide at least one input to this query otherwise no elements will be pulled. You can pull Loadable Families and System Families using this node.

You can use Revit interface to check required inputs for FamilyFilterQuery. Family Name and Family Type Name can be found under Type Properties. In this case, System Families prefix "System Family:" shall be omitted for Family name input.  

### Logical Filter Queries
```
DataManipulation -> FilterQuery -> LogicalAndFilterQuery
DataManipulation -> FilterQuery -> LogicalOrFilterQuery   
``` 
There are two logical filter queries which allows to combine multiple filter queries:
* LogicalAndFilterQuery - combines filter queries by logical and operator. All separate queries have to be fulfilled to pull specific Revit element.
* LogicalOrFilterQuery - combines filter queries by logical or operator. At least one filter query have to be fulfilled to pull specific Revit element.  

### OpenWorksetsFilterQuery
```
DataManipulation -> FilterQuery -> OpenWorksetsFilterQuery
``` 
### SelectionFilterQuery
```
DataManipulation -> FilterQuery -> SelectionFilterQuery
``` 
SelectionFilterQuery allows you to pull specific Revit Elements by:
* Elements selected in Revit interface
* Provided ElementIds of Revit elements. One of the ways to get ElementId from Revit model is by selecting element and using "IDs of Selection" tool. 
* Provided UniqueIds of Revit elements



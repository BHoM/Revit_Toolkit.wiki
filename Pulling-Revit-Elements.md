You can pull Revit elements from model by using BHoM "general" Queries such as FilterQuery or Revit specific Filter Queries.

## Revit Specific Filter Queries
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
ActiveWorksetFilterQuery allows to pull Revit Elements from Active Revit Workset

### Logical Filter Queries
There are two logical filter queries which allows to combine multiple filter queries:
* LogicalAndFilterQuery - Combines filter queries by logical and operator
* LogicalOrFilterQuery - Combines filter queries by logical or operator


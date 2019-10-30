This chapter will describe logic of the pull functionality for Revit_Toolkit.

## Step 1 - Getting request chain

First step is to determine list of Revit ElementIds will be pulled by provided `IRequest`.List of all "nested" IRequest per ElementId has to be collected, keeping in mind that Revit_Toolkit supports logical combinations of `IRequest` (`Or` and `And`).The list also determines BHoM Discipline for Element to be pulled. To sum up, there are two reasons for collecting IRequest as a list of "nested" requests rather than single main request:
1. Some of the request does not ambiguously delimit Discipline (Example: Wall queried by `SelectionFilterQuery` can be pulled as 'IPhysical', structural 'Panel' therefore request has to be more specific)
1. Discipline can be assigned by nested request.

`FilterRequestDictionary` method is used to obtain list of requests for certain ElementId. This method returns Dictionary of ElementIds to be pulled and its requests chain:

![FilterRequestDictionary](https://github.com/BHoM/documentation/blob/master/wiki/images/Revit_Toolkit/Pulling%20Revit%20Elements%20Details/FilterRequestDictionary.PNG)

The picture above shows example of Request can be split into three lists/chains:
1. Request 1 -> Logical Request 4 -> Logical Request 5
2. Request 2 -> Logical Request 4 -> Logical Request 5
3. Request 3 -> Logical Request 5

# Step 2 - Pulling Revit Elements

Once request chains for every Revit ElementId has been collected, then next step is to determine discipline and PullSettings will be used to convert Revit Element to BHoM Objects. Discipline can be taken from following sources:
1. Directly from request in case request uniquely determine to what object Revit Element has to be converted (Example FilterRequest provided with BHoM Type)
2. Indirectly from request in case user assigned 'DefaultDiscipline' to request (Example: for some objects 'SelectionFilterRequest' does not determine unambiguously) 

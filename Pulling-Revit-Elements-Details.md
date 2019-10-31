This chapter will describe logic of the pull functionality for Revit_Toolkit.

## Step 1 - Getting request chain

Method `protected override IEnumerable<IBHoMObject> Read(IRequest request)`

First step is to determine list of Revit ElementIds will be pulled by provided `IRequest`.List of all "nested" IRequest per ElementId has to be collected, keeping in mind that Revit_Toolkit supports logical combinations of `IRequest` (`Or` and `And`).The list also determines BHoM Discipline for Element to be pulled. To sum up, there are two reasons for collecting IRequest as a list of "nested" requests rather than single main request:
1. Some of the request does not ambiguously delimit Discipline (Example: Wall queried by `SelectionFilterQuery` can be pulled as 'IPhysical', structural 'Panel' therefore request has to be more specific)
1. Discipline can be assigned by nested request.

`FilterRequestDictionary` method is used to obtain list of requests for certain ElementId. This method returns Dictionary of ElementIds to be pulled and its requests chain:

![FilterRequestDictionary](https://github.com/BHoM/documentation/blob/master/wiki/images/Revit_Toolkit/Pulling%20Revit%20Elements%20Details/FilterRequestDictionary.PNG)

The picture above shows example of Request can be split into three lists/chains:
1. Request 1 -> Logical Request 4 -> Logical Request 5
2. Request 2 -> Logical Request 4 -> Logical Request 5
3. Request 3 -> Logical Request 5

## Step 2 - Preparation for pull of Revit Element

Method `protected override IEnumerable<IBHoMObject> Read(IRequest request)`

Once Revit Element request chains have been collected, then next step is to determine discipline and PullSettings will be used to convert Revit Element to BHoM Objects. Discipline can be taken from following sources:
1. Directly from request in case request uniquely determine to what object Revit Element has to be converted (Example FilterRequest provided with BHoM Type)
2. Indirectly from request in case user assigned 'DefaultDiscipline' to request (Example: for some objects 'SelectionFilterRequest' does not explicit single BHoM Type for Revit Element conversion)
3. From RevitSettings provided for RevitAdapter

Once Discipline is determined for Element then PullSettings are created (if necessary) and assigned. One PullSettings are create per discipline. It is important to not unnecessary duplicate PullSettings because it stores information about all discipline specific, pulled elements.

Additional (not required) step is to determine if element edges shall also be converted to BHoM. Edges geometry will be saved in CustomData `Revit_edges` parameter. 'PullEdges' Equality of Request is used to determine if edges should be converted.

Single Revit Element conversion is next step when PullSettings created and determined.

## Step 3 - Element Conversion

Method `private static IEnumerable<IBHoMObject> Read(Element element, RevitSettings revitSettings, PullSettings pullSettings = null)`

Following diagram shows conversion process from Revit Element to BHoM Object:
![Element Conversion](https://github.com/BHoM/documentation/blob/master/wiki/images/Revit_Toolkit/Pulling%20Revit%20Elements%20Details/ElementConversion.PNG?raw=true)
Comments:
1. Checking if Element has related BHoM Types is done within `Query.BHoMTypes` method.

## FAQ

**Why PullSettings stores information about all discipline specific, pulled elements?**

Revit_Toolkit will store all links between Revit Element and BHoMObject during the proccess of pulling Revit elements and converting it to BHoM. It means Revit_toolkit knows which elements has been already pulled and thanks of that we do not to repeat conversion process each time when we pulling the same elements. This situation usually happen when converting ElementType to BHoM.

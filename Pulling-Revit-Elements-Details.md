Pulling Revit Elements - Details

## Introduction

This chapter will describe logic of the pull functionality for Revit_Toolkit.

First step is to determine list of Revit ElementIds will be pulled by provided `IRequest`.List of all "nested" IRequest per ElementId has to be collected, keeping in mind that Revit_Toolkit supports logical combinations of `IRequest` (`Or` and `And`).The list also determines BHoM Discipline for Element to be pulled. To sum up, there are two reasons for collecting IRequest as a list of "nested" requests rather than single main request:
1. Some of the request does not ambiguously delimit Discipline (Example: Wall queried by `SelectionFilterQuery` can be pulled as 'IPhysical', structural 'Panel' therefore request has to be more specific)
1. Discipline can be assigned by nested request.

`FilterRequestDictionary` method is used to obtain list of requests for certain ElementId. This method returns Dictionary of ElementIds to be pulled and its requests chain:

![FilterRequestDictionary](https://github.com/BHoM/documentation/blob/master/wiki/images/Revit_Toolkit/Pulling%20Revit%20Elements%20Details/FilterRequestDictionary.PNG)

The picture above shows example of Request can be split into three lists/chains:
1. Request 1 -> Logical Request 4 -> Logical Request 5
2. Request 2 -> Logical Request 4 -> Logical Request 5
3. Request 3 -> Logical Request 5


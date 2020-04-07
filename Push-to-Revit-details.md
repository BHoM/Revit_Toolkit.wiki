This chapter explains in detail the Push action - it is recommended to read [Revit Adapter details](Revit-Adapter-Details) section first for the information about mechanics of the adapter itself.

As explained in [Push to Revit basics](Push-to-Revit-basics), there are three action-specific inputs that drive Push:
- **Objects**, an `IEnumerable<IBHoMObject>` to be pushed to Revit
- **Push type** of type `BH.oM.Adapter.PushType` explained in more detail in a [dedicated section](Push-types)
- **Action config** of type `RevitPushConfig`

They are specified as arguments of the `Push` method of `RevitAdapter`. Depending on the thread on which the `Push` method is executed, they will be either sent via Sockets as a data package (if `Push` is executed outside of Revit thread) or passed directly to `RevitUIAdapter` (if everything is run on a single Revit thread).

Next, `RevitUIAdapter` triggers Push action, which, depending on `PushType`, points to a combination of `Delete`, `Create` and `Update` [CRUD methods](https://github.com/BHoM/documentation/wiki/Adapter-Actions#the-crud-paradigm), as explained below. 

- If `PushType` includes deleting Revit elements, `Push` method Collects ElementIds of Revit elements that are [linked to pushed BHoM objects](BHoM-vs-Revit-identity) and deletes them by calling Delete [CRUD method](https://github.com/BHoM/documentation/wiki/Adapter-Actions#the-crud-paradigm).
- If `PushType` includes creating Revit elements, `Push` method creates new Revit elements based on BHoM objects by calling Create [CRUD method](https://github.com/BHoM/documentation/wiki/Adapter-Actions#the-crud-paradigm):
1.
- If `PushType` includes updating Revit elements, `Push` method Collects ElementIds of Revit elements that are [linked to pushed BHoM objects](BHoM-vs-Revit-identity) and updates them by calling Update [CRUD method](https://github.com/BHoM/documentation/wiki/Adapter-Actions#the-crud-paradigm):
1. 

Finally, the successfully pushed BHoM objects are returned to `RevitAdapter` (using a Sockets bypass if `RevitAdapter` and `RevitUIAdapter` do not run on the same thread).

The diagram below ([full size](https://raw.githubusercontent.com/BHoM/documentation/master/wiki/images/Revit_Toolkit/Flowcharts/Push.png)) maps out the above workflow - it should be read as an action-specific variation of the _Adapter action_ stage of the [general Adapter flowchart](Revit-Adapter-Details).

![Push action flowchart](https://github.com/BHoM/documentation/blob/master/wiki/images/Revit_Toolkit/Flowcharts/Push.png)
From user's perspective, Revit_Adapter requires to be set up in two places:
- [Revit]()
- one of the UIs:
    - [Grasshopper]()
    - [Dynamo]()
    - [Excel]()

### Settings
There is a range of settings that can be specified in `RevitSettings` for each adapter instance. These are:
- `ConnectionSettings` - socket connection settings for Revit Adapter
- `FamilyLoadSettings` - Revit family load settings for Revit Adapter - currently it is on prototype stage with limited functionality
- [`MapSettings`]()
- `DistanceTolerance` - used in geometry processing
- `AngleTolerance` - used in geometry processing

### Adapter actions
Once the Adapter is successfully set up, one of the actions can be executed:
- [Pull elements from Revit]()
- [Push BHoM objects to Revit]()
- [Remove elements from Revit]()
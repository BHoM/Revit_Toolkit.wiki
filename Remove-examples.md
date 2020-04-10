### Notes
- It is worth having a look at [Using the BHoM](https://github.com/BHoM/documentation/wiki/Using-the-BHoM) section and the rest of Revit_Toolkit Wiki before reading this page.
- All scripts are presented in both [Grasshopper](Remove-in-Grasshopper) and [Dynamo](Remove-in-Dynamo). All source files are available in [samples](https://github.com/BHoM/samples/tree/master/Revit_Toolkit).
- It is highly recommended to switch to **_Manual_** mode when working with Dynamo and BHoM.

### Removing pinned elements and closed worksets
By default, `Remove` will not delete pinned elements as well as the ones on closed worksets. To enable processing the mentioned groups, the user needs to set the action config (typically created with **Ctrl+Shift+B** menu in Grasshopper and `CreateObject` component in Dynamo). The script below shows how to delete all generic annotations from the model, incl. pinned ones and ones on closed worksets. 

[![Remove pinned in Grasshopper](https://user-images.githubusercontent.com/26874773/78938858-498e0400-7ab3-11ea-9c42-3f5ad0bd60ec.png)](https://user-images.githubusercontent.com/26874773/78938858-498e0400-7ab3-11ea-9c42-3f5ad0bd60ec.png)

------

[![Remove pinned in Dynamo](https://user-images.githubusercontent.com/26874773/78936884-b8695e00-7aaf-11ea-91db-a8453520e660.png)](https://user-images.githubusercontent.com/26874773/78936884-b8695e00-7aaf-11ea-91db-a8453520e660.png)

**Note:** Before reading this page, it is recommended to have a look at [Using the BHoM](https://github.com/BHoM/documentation/wiki/Using-the-BHoM) section.

### Basics
Having the adapter successfully set up, one can start interacting with Revit. In general, `Remove` action is very similar to [`Pull`](Pull-in-Grasshopper) (although instead of pulling it deletes elements). `Remove` component behaves like a standard Grasshopper component, so can be placed on canvas with a standard double left click action. Request, on the other hand, is a solely BHoM type, therefore it is easiest to invoke it with **Ctrl+Shift+B** menu, with an alternative of using `CreateObject` component (`CreateRequest` is currently on prototype stage and does not capture all Requests).

The example below shows a simple exercise of deleting all Revit sheets using category filter. There is a few details that might be worth noticing:
- `FilterByCategory` allows to switch off case sensitivity. This is a general use for most name matching components in Revit_Toolkit.
- Remove will not run as long as it is not activated (`active == true`).

![Remove in Grasshopper](https://user-images.githubusercontent.com/26874773/78932528-f4002a00-7aa7-11ea-85ca-5ba63f57a0e8.gif)

### Removing pinned elements and closed worksets
By default, `Remove` will not delete pinned elements as well as the ones on closed worksets. To enable processing the mentioned groups, the user needs to set the action config (typically created with **Ctrl+Shift+B** menu). The script below ([full size](https://user-images.githubusercontent.com/26874773/78937071-17c76e00-7ab0-11ea-924e-23f0d8390797.png)) shows how to delete all generic annotations from the model, incl. pinned ones and ones on closed worksets. 

![Remove pinned in Grasshopper](https://user-images.githubusercontent.com/26874773/78938858-498e0400-7ab3-11ea-9c42-3f5ad0bd60ec.png)
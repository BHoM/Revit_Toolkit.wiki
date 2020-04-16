RevitAdapter is communicating with Revit via the **Revit Listener** plugin.

Once BHoM is installed (or Revit_Toolkit compiled, if built from source), Revit Listener should automatically load on startup of Revit 2018, 2019 and 2020. 

Activation of the plugin may be required upon starting Revit for the first time after BHoM installation. Simply click _Always Load_ not to see the popup again:

![Security Warning](https://user-images.githubusercontent.com/26874773/78886249-2a18bc00-7a5e-11ea-8c89-1ae9cca436bc.png)

After that, if Revit Listener has been successfully loaded, it should be visible in the `Add-Ins` tab on Revit ribbon.

![Revit Listener](https://user-images.githubusercontent.com/26874773/78885375-c346d300-7a5c-11ea-96a7-c8999e768771.png)

As explained in the [introduction](Revit-Adapter-basics#introduction), only one Revit instance is allowed per each port couple - the latter can be changed by clicking _Update Ports_ button.
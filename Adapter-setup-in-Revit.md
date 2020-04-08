RevitAdapter is communicating with Revit via the Revit Listener plugin. Once BHoM is installed (or Revit_Toolkit compiled), Revit Listener should automatically arm on startup of Revit 2018, 2019 and 2020. On the first run, activation of the plugin may be required - simply click _Always Load_ not to see the popup again.

![Security Warning]()

If Revit Listener has been successfully loaded, it should be visible in the Add-Ins tab on Revit ribbon.

![Revit Listener]()

As explained in the [introduction](Revit-Adapter-basics#introduction), only one Revit instance is allowed per each port couple - the latter can be changed by clicking _Update Ports_ button. It is worth noting that this action should not be required as long as the user is working with only one instance of Revit. In such case default ports can simply be used.
To be able to use Revit_Toolkit for .NET please make sure you have all necessary [references](https://github.com/BHoM/Revit_Toolkit/wiki/References).

## Pull BHoM Objects

![BHoM Pull Sample](https://github.com/BHoM/documentation/blob/master/wiki/images/Revit_Toolkit/C%23%20Samples/BHoMPullSample_1.gif)

Please follow steps below to pull BHoM Objects from Revit via Revit_Toolkit:
1. Load Assemblies
```
string aDirectory = System.IO.Path.GetDirectoryName(System.Reflection.Assembly.GetExecutingAssembly().Location);
BH.Engine.Reflection.Compute.LoadAllAssemblies(aDirectory);
```
Directory shall point out place where all BHoM dlls have been placed

2. Create RevitAdapter
``` 
RevitAdapter aRevitAdapter = new RevitAdapter(null, true);
```
First parameter is RevitSettings which defines behaviour of Pull/Push method of RevitAdapter. Keep null to use default settings.

3. Create filter query to define which elements shall be pulled
```
FilterQuery aFilterQuery = Create.SelectionFilterQuery();
```
SelectionFilterQuery will pull all selected elements in Revit Document. Alternatively you can apply different filter query:
```
FilterQuery aFilterQuery = Create.LogicalAndFilterQuery(Create.CategoryFilterQuery("Mechanical Equipment"), Create.TypeNameFilterQuery("FamilyInstance"));
```
Above filter query will pull all Elemtes of Mechanical Equipment category which are FamilyInstance class (Autodesk.Revit.DB.FamilyInstance)

4. Pull Elements via RevitAdapter
```
List <IBHoMObject> aIBHoMObjectList = aRevitAdapter.Pull(aFilterQuery).Cast<IBHoMObject>().ToList();
```
---
Full sample of Windows Form implementation:
```
    public partial class Form_Main : Form
    {
        public Form_Main()
        {
            InitializeComponent();

            string aDirectory = System.IO.Path.GetDirectoryName(System.Reflection.Assembly.GetExecutingAssembly().Location);
            BH.Engine.Reflection.Compute.LoadAllAssemblies(aDirectory);
        }

        private void Button_Pull_Click(object sender, EventArgs e)
        {
            ListBox_Main.Items.Clear();

            RevitAdapter aRevitAdapter = new RevitAdapter(null, true);

            //FilterQuery aFilterQuery = Create.LogicalAndFilterQuery(Create.CategoryFilterQuery("Mechanical Equipment"), Create.TypeNameFilterQuery("FamilyInstance"));

            FilterQuery aFilterQuery = Create.SelectionFilterQuery();

            List <IBHoMObject> aIBHoMObjectList = aRevitAdapter.Pull(aFilterQuery).Cast<IBHoMObject>().ToList();
            if (aIBHoMObjectList == null)
            {
                MessageBox.Show("Please Select elements in Revit Model");
                return;
            }

            foreach(IBHoMObject aIBHoMObject in aIBHoMObjectList)
            {
                ListBox_Main.Items.Add(string.Format("[{0}] {1} : {2} [Id: {3}]", aIBHoMObject.CategoryName(), aIBHoMObject.FamilyName(), aIBHoMObject.FamilyTypeName(), aIBHoMObject.ElementId()));
            }

        }

        private void Button_Close_Click(object sender, EventArgs e)
        {
            Close();
        }
    }
```
Sample can be downloaded from [here](https://github.com/BHoM/samples/tree/master/Revit_Toolkit/C%23%20Samples)
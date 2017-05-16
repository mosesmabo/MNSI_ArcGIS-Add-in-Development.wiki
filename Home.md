User Manual For Extracting and Processing Spatial Data by Using ArcGIS Addin 'Intersections'

Name: Bo Ma
Student Number: 673642


1 Installation
ArcGIS Desktop Installation: The developed ArcGIS addin 'INTERSECTIONS' has to be operated on ArcGIS Desktop. To install ArcGIS Desktop click the following link: http://desktop.arcgis.com/en/
ArcGIS-OSM-Editor Installation: The manipulating data is provided by OpenStreetMap(https://www.openstreetmap.org). For extracting data from this online dataset, the installation of ArcGIS-OSM-Editor is required. The setup file is stored in folder 'INTERSECTIONS' > 'ArcGIS_Editor_OSM_10_5Desktop' > 'ArcGISOSMEditor10_5'（for 32-bit windows systems） or 'INTERSECTIONS' > 'ArcGIS_Editor_OSM_10_5Desktop' >     'ArcGISOSMEditor10_5_x64'（for 64-bit windows systems）
Toggling 'INTERSECTIONS' toolbars from the Customize dialog box: Click the Customize menu and click Customize Mode > Click the Toolbars tab > Check INTERSECTIONS  toolbar to show it


2 Local Database Creation
Make sure INTERSECTIONS is showing on toolbars > Click PROCESSING MENU > Click Local Database Creation
Specify the folder location where you want the file geodatabase created. (For example: create a new file folder ‘OSM_DB’ in 'Documents', connect the new created file folder by choosing 'File GDB Locations')
Type a name for the geodatabase.
Choose which ArcGIS version you want the file geodatabase to be.
The functionality available in the geodatabase will be limited to the release you choose.
Click 'OK'.
 A file geodatabase is created in the location you specified.


3 [OSM] Data Extraction
Before doing data extraction, the OpenStreetMap(OSM) has to be loaded on ArcGIS Map. There are two methods which are introduced as following: (1)Relaunch ArcGIS Map again by click packaged map layer icon 'OpenStreetMap' in file folder 'INTERSECTIONS'. (2)Add basemap directly on ArcGIS Map by clicking 'add basemap' on extended 'add data' menu on 'standard toolbars', then chose 'OpenStreetMap' as selected and click 'Add'.
Locate your interests area on the showing world map(OSM). Once you have located your area of interest, zoom in to a level where you will easily be able to identify streets and buildings.
Make sure INTERSECTIONS is showing on toolbars > Click PROCESSING MENU > Click '[OSM] Open Street Map Customisation' > Click '[OSM] Data Extraction' 
In the 'Extent of data download' input field, select 'Same as Display'.
In the 'Target Feature Dataset', browse to the location of your default geodatabase which is created on ‘Step 2 Local Database Creation’, and then append the name of the new feature dataset that will be created when the model is run.
Click ‘OK’


4 [OSM] User Defined Customisation
Make sure INTERSECTIONS is showing on toolbars > Click PROCESSING MENU > Click '[OSM] Open Street Map Customisation' > Click '[OSM] Data Extraction' 
Select the extracted street map layer (polylines) as the ‘input features’.
In the 'Out Feature Class', browse to the location of your default geodatabase which is created on ‘Step 2 Local Database Creation’, and then append the name of the new feature dataset that will be created when the model is run.
The below table is showing the types of road in street map feature class. This table is using to detect and select interests feature class based on user’s analysis needs according to the metadata description of OSM in section 5.2(1). 

Click ‘SQL Icon’ to call ‘Query Builder’ and  generate SQL “Expression” for selecting features.

Click ‘OK’


5 [OSM] Trim Street Line
Removes portions of a line that extend a specified distance past a line intersection (dangles). Any line that does not touch another line at both endpoints can be trimmed, but only the portion of the line that extends past the intersection by the specified distance will be removed.
Make sure INTERSECTIONS is showing on toolbars > Click PROCESSING MENU > Click '[OSM] Open Street Map Customisation' > Click '[OSM] Trim Street Lines' 
In the 'Input features' input field, select the customised Street Map feature layer. 
If necessary, input a defined distance value in Dangle Length.
Click ‘OK’.


6 [OSM] Street Map Projection
For calculating the distance at next stage, therefore the street map has to be projected onto a planar space ( convert a dataset from a spherical coordinate system with angular units <such as Geographic> to a planar coordinate system with linear units).
Make sure INTERSECTIONS is showing on toolbars > Click PROCESSING MENU > Click '[OSM] Open Street Map Customisation' > Click '[OSM] Street Map Projection' 
In the 'Input Dataset or Feature Class' input field, select the customised Street Map feature layer.
In the 'Output Dataset or Feature Class', browse to the location of your default geodatabase which is created on ‘Step 2 Local Database Creation’, and then append the name of the new feature dataset that will be created when the model is run.
Define the projected Coordinate for your dataset. (For example, if the study area in Great Melbourne Area, the suggested Coordinates is GDA_1994_MGA_Zone_55. Click the icon in ‘Output Coordinate System’ > Click tab ‘XY Coordinate System’ > Doubleclick ‘Projected Coordinate System’ > Doubleclick ‘National Grids’ > Doubleclick ‘Australia’ > Choose ‘GDA_1994_MGA_Zone_55’ > Click ‘OK’

Click ‘OK’


7 [OSM] Export Customised Street Map
This tool allow user to output the selected feature class to a ‘Shapefile’.
Make sure INTERSECTIONS is showing on toolbars > Click PROCESSING MENU > Click '[OSM] Open Street Map Customisation' > Click '[OSM] Export Customised Street Map' 
In the 'Input Feature' input field, select the projected customised Street Map feature layer.
In the 'Output Folder', browse to the location of your default geodatabase which is created on ‘Step 2 Local Database Creation’.
Click ‘OK’


8 [POIs] Street Intersections Discovery
This tool allow user to detect all the street intersections based on street network.
Make sure INTERSECTIONS is showing on toolbars > Click PROCESSING MENU > Click '[POIs] Point Features Customisation' > Click '[POIs] Street Intersections Discovery' 
In the dialog box 'Select Street Map', browse to the location of your default geodatabase which is created on ‘Step 2 Local Database Creation’, and then select the ‘Shapefile’ data (Projected Customised Street Map) which is created on ‘Step 7 [OSM] Export Customised Street Map’.
Click ‘Generate’

In the dialog box ‘Save As A Points Shapefile’, it will link to the default database location. 
Input a new name for the new generated points Shapfile(street intersections) in ‘Name’.

Click ‘Save’

9 [POIs] Feature Locations Discovery
As the traffic signal lights is a major interest points features to client, therefore the designed function and process is applied to detect traffic lights.
Make sure INTERSECTIONS is showing on toolbars > Click PROCESSING MENU > Click '[POIs] Point Features Customisation' > Click '[POIs] Feature Locations Discovery' 
Select the extracted points data in street map dataset (points) as the ‘input features’.
In the 'Out Feature Class', browse to the location of your default geodatabase which is created on ‘Step 2 Local Database Creation’, and then append the name of the new feature dataset that will be created when the model is run.
Click ‘SQL Icon’ to call ‘Query Builder’ and  generate SQL “Expression” for selecting features. Or type input ‘ highway = “traffic_signals” ’ in ‘Expression’ directly. 
Click ‘OK’


10 [POIs] Map Projection
For calculating the distance at next stage, therefore the street map has to be projected onto a planar space ( convert a dataset from a spherical coordinate system with angular units <such as Geographic> to a planar coordinate system with linear units).
Make sure INTERSECTIONS is showing on toolbars > Click PROCESSING MENU > Click '[POIs] Point Features Customisation' > Click ' [POIs] Map Projection' 
In the 'Input Dataset or Feature Class' input field, select the new selected points feature layer(traffic signal lights).
In the 'Output Dataset or Feature Class', browse to the location of your default geodatabase which is created on ‘Step 2 Local Database Creation’, and then append the name of the new feature dataset that will be created when the model is run.
Define the projected Coordinate for your dataset. (For example, if the study area in Great Melbourne Area, the suggested Coordinates is GDA_1994_MGA_Zone_55. Click the icon in ‘Output Coordinate System’ > Click tab ‘XY Coordinate System’ > Doubleclick ‘Projected Coordinate System’ > Doubleclick ‘National Grids’ > Doubleclick ‘Australia’ > Choose ‘GDA_1994_MGA_Zone_55’ > Click ‘OK’

Click ‘OK’


11 [POIs] Merge
This tool allow user to merge two POIs datasets together into one points dataset.
Make sure INTERSECTIONS is showing on toolbars > Click PROCESSING MENU > Click '[POIs] Point Features Customisation' > Click ' [POIs] Merge' 
In the 'Input Feature' input field, select the projected customised POIs feature layer one (traffic lights).
In the 'Input Feature' input field, select the projected customised POIs feature layer two (street intersections).
In the 'Output Dataset', browse to the location of your default geodatabase which is created on ‘Step 2 Local Database Creation’, and then append the name of the new feature dataset that will be created when the model is run.
Click ‘OK’

12 [POIs] Manual Editing
Call ‘Editor’ tool to do Manual Editing on POIs features. Toggling 'Editor' toolbars from the Customize dialog box: Click the Customize menu and click Customize Mode > Click the Toolbars tab > Check ‘Editor’ toolbar to show it.
Link to ‘Editor’ tool introduction: http://desktop.arcgis.com/en/arcmap/10.3/manage-data/editing/a-quick-tour-of-editing.htm 

13 [POIs] Euclidean Distances
This tool allow user to calculate the euclidean distance between each two POIs.
Make sure INTERSECTIONS is showing on toolbars > Click PROCESSING MENU > Click '[POIs] Point Features Customisation' > Click '[POIs] Euclidean Distances' 
In the 'Input Feature' input field, select the projected customised Merged Points Of Interests (POIs) feature layer (Merged POIs). 
In the 'Near Feature' input field, select the projected customised Merged Points Of Interests (POIs) feature layer (Merged POIs).
In the 'Output Table', browse to the location of your default geodatabase which is created on ‘Step 2 Local Database Creation’, and then append the name of the new feature dataset that will be created when the model is run.
Click ‘OK’



14 [POIs]Data output
This tool allow user to output the selected feature class to a ‘Shapefile’ as the final output.
Make sure INTERSECTIONS is showing on toolbars > Click PROCESSING MENU > Click '[POIs] Point Features Customisation' > Click '[POIs]Data output' 
In the 'Input Feature' input field, select the projected customised Points Of Interests (POIs) feature layer.
In the 'Output Folder', browse to the location of your default geodatabase which is created on ‘Step 2 Local Database Creation’.
Click ‘OK’.

Reference:
OpenStreetMap Data in Layered GIS Format, Version 0.6.7 - 2015-09-22, Frederik Ramm <frederik.ramm@geofabrik.de>


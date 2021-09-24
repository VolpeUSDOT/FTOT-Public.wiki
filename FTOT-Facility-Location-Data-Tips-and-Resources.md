This section provides tips and resources for locating or preparing your own GIS-based facility location data for an FTOT analysis.

As mentioned in the core FTOT Documentation, FTOT includes default facility location data with point feature classes representing the geographic centroid of the most populated place in every US county. The below guidance is specific to leveraging other facility location data or creating your own.

ArcGIS Pro is a required dependency for running FTOT. While you are not required to use ArcGIS Pro to undertake an FTOT analysis (FTOT automatically leverages its functionality in the background), it does provide additional GIS functionality which can help you prepare your FTOT inputs and analyze and visualize your FTOT outputs. The below tips and resources reference ArcGIS Pro functionality.

# Existing Data
* Any standard GIS-formatted point feature class (e.g. shapefile, file geodatabase, etc.) is acceptable. The key requirements are that:
  * There should be distinct feature classes representing each FTOT facility type (e.g. raw material producers, processors, and ultimate destinations).
  * The feature classes must contain a “facility_name” attribute populated with unique facility names for each facility. These facility names must be the same facility names represented in your commodity csvs. 
* In the likely event that the facility_name field name is not included with a pre-existing GIS feature class you are hoping to utilize, you can use ArcGIS Pro to [add a new field](https://pro.arcgis.com/en/pro-app/latest/tool-reference/data-management/add-field.htm) and then [calculate the contents of that new field based on another existing field](https://pro.arcgis.com/en/pro-app/latest/tool-reference/data-management/calculate-field.htm). Alternatively, you can rename an existing attribute to “facility_name” using the "[Alter Field](https://pro.arcgis.com/en/pro-app/latest/tool-reference/data-management/alter-field-properties.htm)" tool.

# Potential FTOT Facility GIS Data Sources
* U.S. Energy Information Administration: https://www.eia.gov/maps/layer_info-m.php Contains shapefiles with the locations of biodiesel plants, power plants, and other energy-related facilities
* Bureau of Transportation Statistics: https://data-usdot.opendata.arcgis.com/ Facility location information includes airports, ports, air-to-truck intermodal freight facilities, and other facilities.

# Creating your Own Data
The below section walks you through creating your own facility location data using the quick start county-based facility location data as a template.

* Open ArcGIS Pro and create a blank map template, saving the project in a directory of your choice.   
## Building Facility Data from the Template Facilities
* FTOT comes with template facilities geodatabases prepopulated with the populated place centroids of every US county (the point representing each county is placed at the geographic center of the place with the highest population in each county). If you installed FTOT in the default location, it can be found in C:\FTOT\scenarios\quick_start\input_data\facilities.gdb
* The three feature classes inside this geodatabase can be added to your blank map using the Add Data button.
* The facilities can easily be viewed, queried and subset in ArcGIS Pro. The attribute table for each feature class contains the Federal Information Processing Standards (FIPS) code for each county, the county name, and a unique facility name. Each feature class (rmp, proc, and dest) is identical except for the facility names (i.e., Autauga County, Alabama has a facility name of ‘rmp_01001’ in the rmp feature class, a facility name of ‘proc_01001’ in the proc feature class, and a facility name of ‘dest_010001’ in the dest feature class. 
* These facility locations may be just fine for some FTOT scenarios, but if not, these feature classes can be used as a template your own unique facilities.
* If you wish to add your own unique facility locations to an FTOT scenario, it’s best to start with a copy of these template feature classes, rather than modifying the data that is stored in the quickstart scenario folder.
* You can copy these feature classes into a working directory using Windows Explorer, or alternatively within ArcGIS Pro use the ‘Export Features’ tool by right clicking on each feature class and selecting Data Export Features to save them in your working directory. You can name them however you wish, but it’s best to continue using a unique feature class name for each facility type (raw material producers, processors, and ultimate destinations). You will need to know the full path to these feature classes when you set up your scenario configuration file (xml), as these feature classes have to referenced directly.
* Using the Export Features tool will automatically add these new feature classes to your map. The old (original copies) of the feature class can be removed from your map.
* If you wish to start with a blank template, or at least delete a large subset of facilities from the template, you can use select by attribute or select by location queries in ArcGIS Pro to select feature classes that you do not want to preserve. These can then be deleted within an ArcGIS Pro Edit session. For more information on deleting feature classes, consult the ArcGIS Pro documentation here: https://pro.arcgis.com/en/pro-app/latest/help/editing/delete-features-and-parts-of-features.htm  Deleting features is completely optional—you can certainly just build on top of the existing default facilities feature class.
* Under the ArcGIS Pro Map tab, there is Locate button (with a binoculars icon) that you can select, this opens up an interface that allows you to locate features based on a name, address, or other identifying information. If there is a facility that you wish to add to your facility feature class, right click on the result, select Add to Feature Class, and then select the appropriate feature class (rmp, proc or dest). Press OK. You may need to login to your ArcGIS account for this to work properly.
* Alternatively, if you know where the facility is and you’d simply like to add a location to your feature class without searching for it first, navigate to the Edit tab in ArcGIS Pro, select the Create button, and then select the feature class for which you are adding facilities. Ensure that the ‘Point’ icon is selected and then click click on the location on the map you wish to create a facility. A new feature will be added to the last row in the feature class’s attribute table. Open up the attribute table, and fill in any appropriate fields. Again, the only required field is facility_name, but you may wish to populate existing or create new fields to include additional information about the facility in your feature class.
Building Facility Data from other sources.


	


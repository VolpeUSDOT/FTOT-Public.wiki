This section provides tips and resources for locating or preparing custom GIS-based facility location data for an FTOT analysis.

As mentioned in the core FTOT Documentation, FTOT includes default facility location data with point feature classes representing the geographic centroid of the most populated place in every US county. The below guidance is specific to leveraging other facility location data or creating your own.

ArcGIS Pro is a required dependency for running FTOT. While users are not required to run ArcGIS Pro to undertake an FTOT analysis (FTOT automatically leverages its functionality in the background), it does provide additional GIS functionality which can help prepare FTOT inputs, plus analyze and visualize FTOT outputs. The below tips and resources reference ArcGIS Pro functionality.

# Existing Data
* Any standard GIS-formatted point feature class (e.g. shapefile, file geodatabase, etc.) is acceptable. The key requirements are that:
  * There should be distinct feature classes representing each FTOT facility type (e.g. raw material producers, processors, and ultimate destinations).
  * The feature classes must contain a “facility_name” attribute populated with unique facility names for each facility. These facility names must be the same facility names represented in the scenario's commodity csvs. 
* In the likely event that the facility_name field name is not included with a pre-existing GIS feature class you are hoping to utilize, you can use ArcGIS Pro to [add a new field](https://pro.arcgis.com/en/pro-app/latest/tool-reference/data-management/add-field.htm) and then [calculate the contents of that new field based on another existing field](https://pro.arcgis.com/en/pro-app/latest/tool-reference/data-management/calculate-field.htm). Alternatively, rename an existing attribute to “facility_name” using the "[Alter Field](https://pro.arcgis.com/en/pro-app/latest/tool-reference/data-management/alter-field-properties.htm)" tool.

# Potential FTOT Facility GIS Data Sources
* [U.S. Energy Information Administration](https://www.eia.gov/maps/layer_info-m.php): Contains shapefiles with the locations of biodiesel plants, power plants, and other energy-related facilities
* [Bureau of Transportation Statistics](https://data-usdot.opendata.arcgis.com/): Facility location information includes airports, ports, air-to-truck intermodal freight facilities, and other facilities.
* [U.S. Environmental Protection Agency Facility Registry Data](https://www.epa.gov/frs/geospatial-data-download-service)

# Creating Custom Facility Location Data
The below section walks the FTOT user through ArcGIS Pro functionality and tools that can help the user create custom facility location data using the quick start county-based facility location data as a template.

## Tutorial: Accessing the Template Facility Location Data in ArcGIS Pro
* Open ArcGIS Pro and create a blank map template, saving the project in a directory of your choice.
![image](https://user-images.githubusercontent.com/18051014/135001401-47559366-d039-4229-89e0-a67c1a2bc836.png)
* As mentioned above, FTOT comes with a template facility location geodatabase prepopulated with the populated place centroids of every US county (the point representing each county is placed at the geographic center of the place with the highest population in each county). Users who installed FTOT in the default location can find it in C:\FTOT\scenarios\quick_start\input_data\facilities.gdb
* The three feature classes inside this geodatabase can be added to a blank map using the Add Data button.
![image](https://user-images.githubusercontent.com/18051014/135001429-c76f1dac-7153-40e6-ae9f-69f47c8adc9d.png)
* The existing facilities can easily be viewed, queried and subset in ArcGIS Pro.
* The attribute table for each feature class contains the Federal Information Processing Standards (FIPS) code for each county, the county name, and a unique facility name. Each feature class (rmp, proc, and dest) is identical except for the facility names (i.e., Autauga County, Alabama has a facility name of ‘rmp_01001’ in the rmp feature class, a facility name of ‘proc_01001’ in the proc feature class, and a facility name of ‘dest_010001’ in the dest feature class. 
* The default facility locations may be sufficient for certain FTOT scenarios, but if not, these feature classes can be used as templates for a custom facility location dataset.

## Tutorial: Building Custom Facility Location Data from the Template in ArcGIS Pro
* Users who wish to add their own unique facility locations to an FTOT scenario should start with a copy of these template feature classes, rather than modifying the data that is stored in the quickstart scenario folder.
* Users can copy these feature classes into a working directory using Windows Explorer, or alternatively within ArcGIS Pro using the ‘Export Features’ tool by right clicking on each feature class and selecting Data--> Export Features to save them into a working directory. Users who wish to only bring a subset of the default features into their customized feature class should simply establish that subset using ArcGIS Pro functionality before they undertake the export. For example, users interested in subsetting the facilities to a selection can [select interactively](https://pro.arcgis.com/en/pro-app/latest/help/mapping/navigation/select-features-interactively.htm), use the [Select by Attribute tool](https://pro.arcgis.com/en/pro-app/latest/help/mapping/navigation/select-features-using-attributes.htm) or use the [Select by Location](https://pro.arcgis.com/en/pro-app/latest/help/mapping/navigation/select-features-by-location.htm) tool within ArcGIS Pro to subset each relevant feature class.
* The new user-created facility location feature classes do not need to have the same names as the template feature classes, but it is best to continue using a unique feature class name for each facility type (raw material producers, processors, and ultimate destinations). Users will need to know the full path to these feature classes so that they can be referenced in the FTOT scenario's configuration file (xml).
* Using the Export Features tool will automatically add these new feature classes to the ArcGIS Pro map. The old (original copies) of the feature class can be removed from the map.
* If you wish to start with a blank template, or at least delete a large subset of facilities from the template, you can use select by attribute or select by location queries in ArcGIS Pro to select features to be deleted. These can then be deleted within an ArcGIS Pro Edit session. For more information on deleting feature classes, consult the ArcGIS Pro documentation here: https://pro.arcgis.com/en/pro-app/latest/help/editing/delete-features-and-parts-of-features.htm  Deleting features is completely optional— users can add features without removing existing features.
* Under the ArcGIS Pro Map tab, there is Locate button (with a binoculars icon) that you can select, this opens up an interface that allows you to locate features based on a name, address, or other identifying information. If there is a facility that you wish to add to your facility feature class, right click on the result, select Add to Feature Class, and then select the appropriate feature class (rmp, proc or dest). Press OK. You may need to login to your ArcGIS account for this to work properly.
* Alternatively, if you know where the facility is and you’d simply like to add a location to your feature class without searching for it first, navigate to the Edit tab in ArcGIS Pro, select the Create button, and then select the feature class for which you are adding facilities. Ensure that the ‘Point’ icon is selected and then click click on the location on the map you wish to create a facility. A new feature will be added to the last row in the feature class’s attribute table. Open up the attribute table, and fill in any appropriate fields. Again, the only required field is facility_name, but you may wish to populate existing or create new fields to include additional information about the facility in your feature class.

## Building Facility Location Data from Scratch
* More experienced GIS users are welcome to build their own facility location data from scratch (rather than the template that comes with FTOT). As previously mentioned, the only requirements are that it be a standard GIS data format, each facility type must have its own feature class, and each feature class must contain a field called facility_name with a unique identifier for each facility. ArcGIS Pro documentation on building point feature classes from scratch can be found [here](https://pro.arcgis.com/en/pro-app/latest/help/editing/create-point-and-multipoint-features.htm).


	


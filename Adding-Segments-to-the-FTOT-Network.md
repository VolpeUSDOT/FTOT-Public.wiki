The following instructions walk FTOT users through the process of adding segments to the existing default FTOT Multimodal Network. This might be useful in scenarios in which a key road is missing from the default FTOT network-- or you wish to include a proposed or under construction pipeline in your analysis.

Note that for pipeline, the process is somewhat more complicated—feel free to skip the **PIPELINE NOTE ONLY** sections if adding segments to other modes in the FTOT network (road, rail and water).

1. Make a copy of the default FTOT multimodal network geodatabase (e.g., C:/FTOT/scenarios/common_data/networks/Public_Intermodal_Network_2010_3.gdb). You can save it the same directory, but make sure to rename it to distinguish it from the default network.

2. Open your GIS software of choice (e.g., ArcGIS Pro) and navigate to the copy you just made of the network geodatabase. Identify the mode for which you wish to add additional network segments (road, rail, water, crude pipeline or petroleum product pipeline). If not pipeline, finding the right feature class to modify is simple—choose the ‘road’, ‘rail’ or ‘water’ feature class and add it to an existing map. If pipeline, read the following note.

**PIPELINE NOTE ONLY:** There are three pipeline feature classes provided for both crude oil and petroleum products. The reason for the added complexity is due to the unique nature of the pipeline network—unlike the other modes, FTOT limits possible movements along the pipeline to known tariffs (specific origin-destination movements) and does not allow commodities to flow freely on or off the network like other modes. To help enforce that restriction, FTOT utilizes three different feature classes for each commodity. Section 3.2 of the main FTOT documentation provides a brief description of how each feature class differs. However, the main takeaway is that once you determine the commodity you are utilizing (crude or petroleum product), you should focus on the feature class ending in “trf_rts”.  The FTOT team currently does not support the modification of the other two pairs of feature classes (pipeline_crude and pipeline_crude_trf_sgmts / pipeline_prod and pipeline_prod_trf_sgmnts), which are only utilized in capacity-constrained scenarios. As a result, we only recommend adding additional pipeline movements to the FTOT network in scenarios where the capacity constraint and background flows are disabled.

3. Once you have opened your desired network mode’s GIS feature class, use your GIS functionality to digitize new segments where necessary. When adding new segments, use your GIS to draw a new connection between an origin and destination. For guidance on creating polyline features in ArcGIS Pro, refer [here](https://pro.arcgis.com/en/pro-app/latest/help/editing/create-polyline-features.htm). For road, rail, and water, ensure that any new segments are [snapped](https://pro.arcgis.com/en/pro-app/latest/help/editing/snap-while-creating-geometry.htm) into the existing network. You will also need to [split](https://pro.arcgis.com/en/pro-app/latest/help/editing/split-a-feature.htm) the existing network at any new junctions in the network that are made. If you do not split existing segments where your new segments intersect the existing network, they will be unreachable from the rest of the network. In most cases, this prevents them from being utilized in FTOT scenarios.

**PIPELINE NOTE ONLY:** make sure to start drawing at the origin and end at the destination of a particular pipeline movement—the order matters, as two-way movements along pipelines are not allowed as is the case for the other modes.
 
4. Once you have completed generating your new feature geometry, you will need to turn your attention to the new feature attributes. Examine the mode feature class’s attributes to get familiar with how the feature class is setup.

### For road, attributes that must be populated include:
* FCLASS (Functional Class--using the FHWA approved Functional Classification System. More information available [here](https://www.fhwa.dot.gov/policyinformation/hpms/fieldmanual/page04.cfm#toc248828519)). 
* URBAN_CODE (U.S. Census Urban Area Code-- more information available [here](https://www.fhwa.dot.gov/policyinformation/hpms/fieldmanual/page04.cfm#toc249159687)) When in doubt, simply utilize the same urban code that is entered for existing road segments in the surrounding area. This attribute is necessary in order to determine whether the roadway is classified as urban or rural, which impacts emissions reporting.
* Artificial— should be set to 0 for all added segments.
* MODE_TYPE— should be set to ‘road’.
* MILES— select any new or modified road segments (including any segments that you split in order to connect in new road segments) and use the [Calculate Geometry] (https://pro.arcgis.com/en/pro-app/latest/tool-reference/data-management/calculate-geometry-attributes.htm) tool to calculate the mileage of each road segment.
* Additionally, volume, capacity, and VCR (volume capacity ratio) must be populated if capacity or background flows are enabled. Volume and capacity must be entered in terms of vehicles per day and volume capacity ratio simply needs to be entered as volume divided by capacity.
* All other attributes are optional.

### For rail, attributes that must be populated include:
* Density_Code: Valid values include any number from 3 to 7. A higher number within this range means FTOT will prioritize flows over lower numbers with mileage being equal. Density codes for the public network are based on the following rules:
-Density Code 7—STRACNET (Strategic Rail Corridor Network)- Class 1 Ownership
-Density Code 6—Other STRACNET (non-Class 1 Ownership)
-Density Code 5—Class 1 Ownership (non-STRACNET)
-Density Code 4—Class 1 Rights (non-STRACNET)
-Density Code 3—Non-Class 1 (non-STRACNET)
* Artificial— should be set to 0 for all added segments.
* MODE_TYPE— should be set to ‘rail’.
* MILES— select any new or modified rail segments (including any segments that you split in order to connect in new rail segments) and use the [Calculate Geometry] (https://pro.arcgis.com/en/pro-app/latest/tool-reference/data-management/calculate-geometry-attributes.htm) tool to calculate the mileage of each rail segment.
* Additionally, capacity must be populated if you plan to use the network for capacitated scenarios. Capacity must be entered in terms of train cars per day. (The public FTOT network does not have background flow data available— therefore, the volume and VCR fields for new segments can be left blank.)
* All other attributes are optional.

### For water, attributes that must be populated include:
* TOT_UP_DWN (the tonnage of any freight that flows on the segment)— this data is populated in other segments by the USACE National Waterway Network and can be estimated or based on nearby segments.
* Artificial— should be set to 0 for all added segments.
* MODE_TYPE— should be set to ‘water’.
* MILES— select any new or modified water segments (including any segments that you split in order to connect in new water segments) and use the [Calculate Geometry] (https://pro.arcgis.com/en/pro-app/latest/tool-reference/data-management/calculate-geometry-attributes.htm) tool to calculate the mileage of each water segment.
* All other attributes are optional.

### For pipeline, attributes that must be populated include:
* Base_Rate (this is the cost to flow this particular movement in cents per barrel)
* Tariff_ID (sequential unique number— use any number that is not already used)
* Artificial— should be set to 0 for all added segments.
* Commodity- (‘Crude Oil’ or ‘Petroleum Products’ depending on the commodity)
* MODE_TYPE—should be set to ‘pipeline_crude_trf_rts’ or ‘pipeline_prod_trf_rts’ depending on the commodity.
* MILES— select any new or modified pipeline segments (including any segments that you split in order to connect in new pipeline segments) and use the [Calculate Geometry] (https://pro.arcgis.com/en/pro-app/latest/tool-reference/data-management/calculate-geometry-attributes.htm) tool to calculate the mileage of each pipeline segment.
* All other attributes are optional.

Following Steps 1-4 above will allow scenarios to utilize these new segments— except in cases where these new segments need to be directly connected to existing intermodal facilities (e.g. to allow for multimodal movements). For enabling multimodal movements with these new segments, continue on with steps 5-6 below. Otherwise, skip to Step 7.

5. In some cases, particularly in situations where you have added new pipeline tariffs, you may need to add additional intermodal facilities to the network. Open up your custom network’s ‘intermodal’ feature class. The easiest method is to add intermodal facilities at the new segment’s start or end points— this eliminates the need to digitize ‘artificial links’ to connect the new segments to the new intermodal facilities. You can use GIS functionality to ‘snap’ these points to exactly the start and end points of the segment(s) that were added. Modify the attributes of these new intermodal facilities off of the attributes provided for the other intermodal facilities. The essential columns to populate for each new intermodal facility are to populate “Y” for any modes that the intermodal facility is supposed to connect to.

6. Artificial links will need to be manually added to connect any other relevant modes to these new intermodal facilities. This involves opening up the relevant mode feature class and tracing new connections between the intermodal facility and the mode’s closest existing segment. It's easiest to trace these connectors so they connect into existing nodes (intersections) in the mode’s network. Otherwise, you will have to split the existing network at these new nodes to ensure that the artificial links are actually accessible from the rest of the mode’s network. This [tool](https://pro.arcgis.com/en/pro-app/2.8/help/editing/split-a-feature.htm) can help with that functionality in ArcGIS Pro.  If you do split features in the existing network, you’ll need to recalculate the “MILES” field with updated mileage. Once the new artificial segment is digitized, assign each new artificial link an “Artificial” attribute of 1 and a MODE_TYPE consistent with the other features in the layer (e.g. ‘road’ for the road feature class). Also, calculate the MILES of the new segment using “Calculate Geometry”. Other attributes can be left blank.

7. Modify your scenario files accordingly to reference your new network. You are now ready to run scenarios using the network.


Have any questions or concerns about the above tutorial? Feel free to contact the FTOT Team or submit an issue on GitHub.


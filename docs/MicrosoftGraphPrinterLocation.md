# MicrosoftGraphPrinterLocation


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**altitude_in_meters** | **float** | The altitude, in meters, that the printer is located at. | [optional] 
**building** | **str** | The building that the printer is located in. | [optional] 
**city** | **str** | The city that the printer is located in. | [optional] 
**country_or_region** | **str** | The country or region that the printer is located in. | [optional] 
**floor** | **str** | The floor that the printer is located on. Only numerical values are supported right now. | [optional] 
**floor_description** | **str** | The description of the floor that the printer is located on. | [optional] 
**latitude** | **float** | The latitude that the printer is located at. | [optional] 
**longitude** | **float** | The longitude that the printer is located at. | [optional] 
**organization** | **List[Optional[str]]** | The organizational hierarchy that the printer belongs to. The elements should be in hierarchical order. | [optional] 
**postal_code** | **str** | The postal code that the printer is located in. | [optional] 
**room_description** | **str** | The description of the room that the printer is located in. | [optional] 
**room_name** | **str** | The room that the printer is located in. Only numerical values are supported right now. | [optional] 
**site** | **str** | The site that the printer is located in. | [optional] 
**state_or_province** | **str** | The state or province that the printer is located in. | [optional] 
**street_address** | **str** | The street address where the printer is located. | [optional] 
**subdivision** | **List[Optional[str]]** | The subdivision that the printer is located in. The elements should be in hierarchical order. | [optional] 
**subunit** | **List[Optional[str]]** |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_printer_location import MicrosoftGraphPrinterLocation

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphPrinterLocation from a JSON string
microsoft_graph_printer_location_instance = MicrosoftGraphPrinterLocation.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphPrinterLocation.to_json())

# convert the object into a dict
microsoft_graph_printer_location_dict = microsoft_graph_printer_location_instance.to_dict()
# create an instance of MicrosoftGraphPrinterLocation from a dict
microsoft_graph_printer_location_from_dict = MicrosoftGraphPrinterLocation.from_dict(microsoft_graph_printer_location_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



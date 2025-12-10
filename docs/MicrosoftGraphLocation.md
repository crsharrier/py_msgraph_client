# MicrosoftGraphLocation


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**address** | [**MicrosoftGraphPhysicalAddress**](MicrosoftGraphPhysicalAddress.md) |  | [optional] 
**coordinates** | [**MicrosoftGraphOutlookGeoCoordinates**](MicrosoftGraphOutlookGeoCoordinates.md) |  | [optional] 
**display_name** | **str** | The name associated with the location. | [optional] 
**location_email_address** | **str** | Optional email address of the location. | [optional] 
**location_type** | [**MicrosoftGraphLocationType**](MicrosoftGraphLocationType.md) |  | [optional] 
**location_uri** | **str** | Optional URI representing the location. | [optional] 
**unique_id** | **str** | For internal use only. | [optional] 
**unique_id_type** | [**MicrosoftGraphLocationUniqueIdType**](MicrosoftGraphLocationUniqueIdType.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_location import MicrosoftGraphLocation

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphLocation from a JSON string
microsoft_graph_location_instance = MicrosoftGraphLocation.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphLocation.to_json())

# convert the object into a dict
microsoft_graph_location_dict = microsoft_graph_location_instance.to_dict()
# create an instance of MicrosoftGraphLocation from a dict
microsoft_graph_location_from_dict = MicrosoftGraphLocation.from_dict(microsoft_graph_location_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



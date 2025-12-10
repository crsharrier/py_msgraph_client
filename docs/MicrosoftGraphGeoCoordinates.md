# MicrosoftGraphGeoCoordinates


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**altitude** | **float** | Optional. The altitude (height), in feet,  above sea level for the item. Read-only. | [optional] 
**latitude** | **float** | Optional. The latitude, in decimal, for the item. Read-only. | [optional] 
**longitude** | **float** | Optional. The longitude, in decimal, for the item. Read-only. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_geo_coordinates import MicrosoftGraphGeoCoordinates

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphGeoCoordinates from a JSON string
microsoft_graph_geo_coordinates_instance = MicrosoftGraphGeoCoordinates.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphGeoCoordinates.to_json())

# convert the object into a dict
microsoft_graph_geo_coordinates_dict = microsoft_graph_geo_coordinates_instance.to_dict()
# create an instance of MicrosoftGraphGeoCoordinates from a dict
microsoft_graph_geo_coordinates_from_dict = MicrosoftGraphGeoCoordinates.from_dict(microsoft_graph_geo_coordinates_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



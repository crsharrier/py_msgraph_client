# MicrosoftGraphOutlookGeoCoordinates


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**accuracy** | **float** | The accuracy of the latitude and longitude. As an example, the accuracy can be measured in meters, such as the latitude and longitude are accurate to within 50 meters. | [optional] 
**altitude** | **float** | The altitude of the location. | [optional] 
**altitude_accuracy** | **float** | The accuracy of the altitude. | [optional] 
**latitude** | **float** | The latitude of the location. | [optional] 
**longitude** | **float** | The longitude of the location. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_outlook_geo_coordinates import MicrosoftGraphOutlookGeoCoordinates

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphOutlookGeoCoordinates from a JSON string
microsoft_graph_outlook_geo_coordinates_instance = MicrosoftGraphOutlookGeoCoordinates.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphOutlookGeoCoordinates.to_json())

# convert the object into a dict
microsoft_graph_outlook_geo_coordinates_dict = microsoft_graph_outlook_geo_coordinates_instance.to_dict()
# create an instance of MicrosoftGraphOutlookGeoCoordinates from a dict
microsoft_graph_outlook_geo_coordinates_from_dict = MicrosoftGraphOutlookGeoCoordinates.from_dict(microsoft_graph_outlook_geo_coordinates_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



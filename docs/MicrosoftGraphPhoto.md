# MicrosoftGraphPhoto


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**camera_make** | **str** | Camera manufacturer. Read-only. | [optional] 
**camera_model** | **str** | Camera model. Read-only. | [optional] 
**exposure_denominator** | **float** | The denominator for the exposure time fraction from the camera. Read-only. | [optional] 
**exposure_numerator** | **float** | The numerator for the exposure time fraction from the camera. Read-only. | [optional] 
**f_number** | **float** | The F-stop value from the camera. Read-only. | [optional] 
**focal_length** | **float** | The focal length from the camera. Read-only. | [optional] 
**iso** | **float** | The ISO value from the camera. Read-only. | [optional] 
**orientation** | **float** | The orientation value from the camera. Writable on OneDrive Personal. | [optional] 
**taken_date_time** | **datetime** | Represents the date and time the photo was taken. Read-only. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_photo import MicrosoftGraphPhoto

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphPhoto from a JSON string
microsoft_graph_photo_instance = MicrosoftGraphPhoto.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphPhoto.to_json())

# convert the object into a dict
microsoft_graph_photo_dict = microsoft_graph_photo_instance.to_dict()
# create an instance of MicrosoftGraphPhoto from a dict
microsoft_graph_photo_from_dict = MicrosoftGraphPhoto.from_dict(microsoft_graph_photo_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



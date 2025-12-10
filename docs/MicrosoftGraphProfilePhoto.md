# MicrosoftGraphProfilePhoto


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**height** | **float** | The height of the photo. Read-only. | [optional] 
**width** | **float** | The width of the photo. Read-only. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_profile_photo import MicrosoftGraphProfilePhoto

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphProfilePhoto from a JSON string
microsoft_graph_profile_photo_instance = MicrosoftGraphProfilePhoto.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphProfilePhoto.to_json())

# convert the object into a dict
microsoft_graph_profile_photo_dict = microsoft_graph_profile_photo_instance.to_dict()
# create an instance of MicrosoftGraphProfilePhoto from a dict
microsoft_graph_profile_photo_from_dict = MicrosoftGraphProfilePhoto.from_dict(microsoft_graph_profile_photo_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



# MicrosoftGraphImage


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**height** | **float** | Optional. Height of the image, in pixels. Read-only. | [optional] 
**width** | **float** | Optional. Width of the image, in pixels. Read-only. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_image import MicrosoftGraphImage

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphImage from a JSON string
microsoft_graph_image_instance = MicrosoftGraphImage.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphImage.to_json())

# convert the object into a dict
microsoft_graph_image_dict = microsoft_graph_image_instance.to_dict()
# create an instance of MicrosoftGraphImage from a dict
microsoft_graph_image_from_dict = MicrosoftGraphImage.from_dict(microsoft_graph_image_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



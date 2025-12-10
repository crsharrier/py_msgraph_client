# MicrosoftGraphImageInfo


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**add_image_query** | **bool** | Optional; parameter used to indicate the server is able to render image dynamically in response to parameterization. For example – a high contrast image | [optional] 
**alternate_text** | **str** | Optional; alt-text accessible content for the image | [optional] 
**alternative_text** | **str** |  | [optional] 
**icon_url** | **str** | Optional; URI that points to an icon which represents the application used to generate the activity | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_image_info import MicrosoftGraphImageInfo

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphImageInfo from a JSON string
microsoft_graph_image_info_instance = MicrosoftGraphImageInfo.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphImageInfo.to_json())

# convert the object into a dict
microsoft_graph_image_info_dict = microsoft_graph_image_info_instance.to_dict()
# create an instance of MicrosoftGraphImageInfo from a dict
microsoft_graph_image_info_from_dict = MicrosoftGraphImageInfo.from_dict(microsoft_graph_image_info_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



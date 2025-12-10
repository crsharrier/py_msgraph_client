# MicrosoftGraphVisualInfo


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**attribution** | [**MicrosoftGraphImageInfo**](MicrosoftGraphImageInfo.md) |  | [optional] 
**background_color** | **str** | Optional. Background color used to render the activity in the UI - brand color for the application source of the activity. Must be a valid hex color | [optional] 
**content** | **Dict[str, object]** |  | [optional] 
**description** | **str** | Optional. Longer text description of the user&#39;s unique activity (example: document name, first sentence, and/or metadata) | [optional] 
**display_text** | **str** | Required. Short text description of the user&#39;s unique activity (for example, document name in cases where an activity refers to document creation) | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_visual_info import MicrosoftGraphVisualInfo

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphVisualInfo from a JSON string
microsoft_graph_visual_info_instance = MicrosoftGraphVisualInfo.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphVisualInfo.to_json())

# convert the object into a dict
microsoft_graph_visual_info_dict = microsoft_graph_visual_info_instance.to_dict()
# create an instance of MicrosoftGraphVisualInfo from a dict
microsoft_graph_visual_info_from_dict = MicrosoftGraphVisualInfo.from_dict(microsoft_graph_visual_info_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



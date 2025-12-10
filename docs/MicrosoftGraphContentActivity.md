# MicrosoftGraphContentActivity


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**content_metadata** | [**MicrosoftGraphProcessContentRequest**](MicrosoftGraphProcessContentRequest.md) |  | [optional] 
**scope_identifier** | **str** | The scope identified from computed protection scopes. | [optional] 
**user_id** | **str** | ID of the user. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_content_activity import MicrosoftGraphContentActivity

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphContentActivity from a JSON string
microsoft_graph_content_activity_instance = MicrosoftGraphContentActivity.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphContentActivity.to_json())

# convert the object into a dict
microsoft_graph_content_activity_dict = microsoft_graph_content_activity_instance.to_dict()
# create an instance of MicrosoftGraphContentActivity from a dict
microsoft_graph_content_activity_from_dict = MicrosoftGraphContentActivity.from_dict(microsoft_graph_content_activity_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



# MicrosoftGraphItemActivity


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**access** | **Dict[str, object]** |  | [optional] 
**activity_date_time** | **datetime** | Details about when the activity took place. Read-only. | [optional] 
**actor** | [**MicrosoftGraphIdentitySet**](MicrosoftGraphIdentitySet.md) |  | [optional] 
**drive_item** | [**MicrosoftGraphDriveItem**](MicrosoftGraphDriveItem.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_item_activity import MicrosoftGraphItemActivity

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphItemActivity from a JSON string
microsoft_graph_item_activity_instance = MicrosoftGraphItemActivity.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphItemActivity.to_json())

# convert the object into a dict
microsoft_graph_item_activity_dict = microsoft_graph_item_activity_instance.to_dict()
# create an instance of MicrosoftGraphItemActivity from a dict
microsoft_graph_item_activity_from_dict = MicrosoftGraphItemActivity.from_dict(microsoft_graph_item_activity_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



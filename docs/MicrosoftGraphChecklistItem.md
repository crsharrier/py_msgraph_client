# MicrosoftGraphChecklistItem


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**checked_date_time** | **datetime** | The date and time when the checklistItem was finished. | [optional] 
**created_date_time** | **datetime** | The date and time when the checklistItem was created. | [optional] 
**display_name** | **str** | Indicates the title of the checklistItem. | [optional] 
**is_checked** | **bool** | State that indicates whether the item is checked off or not. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_checklist_item import MicrosoftGraphChecklistItem

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphChecklistItem from a JSON string
microsoft_graph_checklist_item_instance = MicrosoftGraphChecklistItem.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphChecklistItem.to_json())

# convert the object into a dict
microsoft_graph_checklist_item_dict = microsoft_graph_checklist_item_instance.to_dict()
# create an instance of MicrosoftGraphChecklistItem from a dict
microsoft_graph_checklist_item_from_dict = MicrosoftGraphChecklistItem.from_dict(microsoft_graph_checklist_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



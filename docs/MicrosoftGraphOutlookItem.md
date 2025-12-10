# MicrosoftGraphOutlookItem


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**categories** | **List[Optional[str]]** | The categories associated with the item | [optional] 
**change_key** | **str** | Identifies the version of the item. Every time the item is changed, changeKey changes as well. This allows Exchange to apply changes to the correct version of the object. Read-only. | [optional] 
**created_date_time** | **datetime** | The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z | [optional] 
**last_modified_date_time** | **datetime** | The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_outlook_item import MicrosoftGraphOutlookItem

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphOutlookItem from a JSON string
microsoft_graph_outlook_item_instance = MicrosoftGraphOutlookItem.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphOutlookItem.to_json())

# convert the object into a dict
microsoft_graph_outlook_item_dict = microsoft_graph_outlook_item_instance.to_dict()
# create an instance of MicrosoftGraphOutlookItem from a dict
microsoft_graph_outlook_item_from_dict = MicrosoftGraphOutlookItem.from_dict(microsoft_graph_outlook_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



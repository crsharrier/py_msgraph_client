# MicrosoftGraphItemRetentionLabel


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**is_label_applied_explicitly** | **bool** | Specifies whether the label is applied explicitly on the item. True indicates that the label is applied explicitly; otherwise, the label is inherited from its parent. Read-only. | [optional] 
**label_applied_by** | [**MicrosoftGraphIdentitySet**](MicrosoftGraphIdentitySet.md) |  | [optional] 
**label_applied_date_time** | **datetime** | The date and time when the label was applied on the item. The timestamp type represents date and time information using ISO 8601 format and is always in UTC. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z. Read-only. | [optional] 
**name** | **str** | The retention label on the document. Read-write. | [optional] 
**retention_settings** | [**MicrosoftGraphRetentionLabelSettings**](MicrosoftGraphRetentionLabelSettings.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_item_retention_label import MicrosoftGraphItemRetentionLabel

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphItemRetentionLabel from a JSON string
microsoft_graph_item_retention_label_instance = MicrosoftGraphItemRetentionLabel.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphItemRetentionLabel.to_json())

# convert the object into a dict
microsoft_graph_item_retention_label_dict = microsoft_graph_item_retention_label_instance.to_dict()
# create an instance of MicrosoftGraphItemRetentionLabel from a dict
microsoft_graph_item_retention_label_from_dict = MicrosoftGraphItemRetentionLabel.from_dict(microsoft_graph_item_retention_label_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



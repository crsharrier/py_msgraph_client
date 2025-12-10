# MicrosoftGraphRetentionLabelSettings


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**behavior_during_retention_period** | [**MicrosoftGraphSecurityBehaviorDuringRetentionPeriod**](MicrosoftGraphSecurityBehaviorDuringRetentionPeriod.md) |  | [optional] 
**is_content_update_allowed** | **bool** | Specifies whether updates to document content are allowed. Read-only. | [optional] 
**is_delete_allowed** | **bool** | Specifies whether the document deletion is allowed. Read-only. | [optional] 
**is_label_update_allowed** | **bool** | Specifies whether you&#39;re allowed to change the retention label on the document. Read-only. | [optional] 
**is_metadata_update_allowed** | **bool** | Specifies whether updates to the item metadata (for example, the Title field) are blocked. Read-only. | [optional] 
**is_record_locked** | **bool** | Specifies whether the item is locked. Read-write. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_retention_label_settings import MicrosoftGraphRetentionLabelSettings

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphRetentionLabelSettings from a JSON string
microsoft_graph_retention_label_settings_instance = MicrosoftGraphRetentionLabelSettings.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphRetentionLabelSettings.to_json())

# convert the object into a dict
microsoft_graph_retention_label_settings_dict = microsoft_graph_retention_label_settings_instance.to_dict()
# create an instance of MicrosoftGraphRetentionLabelSettings from a dict
microsoft_graph_retention_label_settings_from_dict = MicrosoftGraphRetentionLabelSettings.from_dict(microsoft_graph_retention_label_settings_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



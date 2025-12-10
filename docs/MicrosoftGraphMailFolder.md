# MicrosoftGraphMailFolder


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**child_folder_count** | **float** | The number of immediate child mailFolders in the current mailFolder. | [optional] 
**display_name** | **str** | The mailFolder&#39;s display name. | [optional] 
**is_hidden** | **bool** | Indicates whether the mailFolder is hidden. This property can be set only when creating the folder. Find more information in Hidden mail folders. | [optional] 
**parent_folder_id** | **str** | The unique identifier for the mailFolder&#39;s parent mailFolder. | [optional] 
**total_item_count** | **float** | The number of items in the mailFolder. | [optional] 
**unread_item_count** | **float** | The number of items in the mailFolder marked as unread. | [optional] 
**child_folders** | [**List[MicrosoftGraphMailFolder]**](MicrosoftGraphMailFolder.md) | The collection of child folders in the mailFolder. | [optional] 
**message_rules** | [**List[MicrosoftGraphMessageRule]**](MicrosoftGraphMessageRule.md) | The collection of rules that apply to the user&#39;s Inbox folder. | [optional] 
**messages** | [**List[MicrosoftGraphMessage]**](MicrosoftGraphMessage.md) | The collection of messages in the mailFolder. | [optional] 
**multi_value_extended_properties** | [**List[MicrosoftGraphMultiValueLegacyExtendedProperty]**](MicrosoftGraphMultiValueLegacyExtendedProperty.md) | The collection of multi-value extended properties defined for the mailFolder. Read-only. Nullable. | [optional] 
**single_value_extended_properties** | [**List[MicrosoftGraphSingleValueLegacyExtendedProperty]**](MicrosoftGraphSingleValueLegacyExtendedProperty.md) | The collection of single-value extended properties defined for the mailFolder. Read-only. Nullable. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_mail_folder import MicrosoftGraphMailFolder

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphMailFolder from a JSON string
microsoft_graph_mail_folder_instance = MicrosoftGraphMailFolder.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphMailFolder.to_json())

# convert the object into a dict
microsoft_graph_mail_folder_dict = microsoft_graph_mail_folder_instance.to_dict()
# create an instance of MicrosoftGraphMailFolder from a dict
microsoft_graph_mail_folder_from_dict = MicrosoftGraphMailFolder.from_dict(microsoft_graph_mail_folder_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



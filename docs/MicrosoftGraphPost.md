# MicrosoftGraphPost


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**categories** | **List[Optional[str]]** | The categories associated with the item | [optional] 
**change_key** | **str** | Identifies the version of the item. Every time the item is changed, changeKey changes as well. This allows Exchange to apply changes to the correct version of the object. Read-only. | [optional] 
**created_date_time** | **datetime** | The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z | [optional] 
**last_modified_date_time** | **datetime** | The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z | [optional] 
**body** | [**MicrosoftGraphItemBody**](MicrosoftGraphItemBody.md) |  | [optional] 
**conversation_id** | **str** | Unique ID of the conversation. Read-only. | [optional] 
**conversation_thread_id** | **str** | Unique ID of the conversation thread. Read-only. | [optional] 
**var_from** | [**MicrosoftGraphRecipient**](MicrosoftGraphRecipient.md) |  | [optional] 
**has_attachments** | **bool** | Indicates whether the post has at least one attachment. This is a default property. | [optional] 
**new_participants** | [**List[MicrosoftGraphRecipient]**](MicrosoftGraphRecipient.md) | Conversation participants that were added to the thread as part of this post. | [optional] 
**received_date_time** | **datetime** | Specifies when the post was received. The DateTimeOffset type represents date and time information using ISO 8601 format and is always in UTC time. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z | [optional] 
**sender** | [**MicrosoftGraphRecipient**](MicrosoftGraphRecipient.md) |  | [optional] 
**attachments** | [**List[MicrosoftGraphAttachment]**](MicrosoftGraphAttachment.md) | Read-only. Nullable. Supports $expand. | [optional] 
**extensions** | [**List[MicrosoftGraphExtension]**](MicrosoftGraphExtension.md) | The collection of open extensions defined for the post. Read-only. Nullable. Supports $expand. | [optional] 
**in_reply_to** | [**MicrosoftGraphPost**](MicrosoftGraphPost.md) |  | [optional] 
**multi_value_extended_properties** | [**List[MicrosoftGraphMultiValueLegacyExtendedProperty]**](MicrosoftGraphMultiValueLegacyExtendedProperty.md) | The collection of multi-value extended properties defined for the post. Read-only. Nullable. | [optional] 
**single_value_extended_properties** | [**List[MicrosoftGraphSingleValueLegacyExtendedProperty]**](MicrosoftGraphSingleValueLegacyExtendedProperty.md) | The collection of single-value extended properties defined for the post. Read-only. Nullable. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_post import MicrosoftGraphPost

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphPost from a JSON string
microsoft_graph_post_instance = MicrosoftGraphPost.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphPost.to_json())

# convert the object into a dict
microsoft_graph_post_dict = microsoft_graph_post_instance.to_dict()
# create an instance of MicrosoftGraphPost from a dict
microsoft_graph_post_from_dict = MicrosoftGraphPost.from_dict(microsoft_graph_post_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



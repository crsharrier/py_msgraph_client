# MicrosoftGraphActivityHistoryItem


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**active_duration_seconds** | **float** | Optional. The duration of active user engagement. if not supplied, this is calculated from the startedDateTime and lastActiveDateTime. | [optional] 
**created_date_time** | **datetime** | Set by the server. DateTime in UTC when the object was created on the server. | [optional] 
**expiration_date_time** | **datetime** | Optional. UTC DateTime when the activityHistoryItem will undergo hard-delete. Can be set by the client. | [optional] 
**last_active_date_time** | **datetime** | Optional. UTC DateTime when the activityHistoryItem (activity session) was last understood as active or finished - if null, activityHistoryItem status should be Ongoing. | [optional] 
**last_modified_date_time** | **datetime** | Set by the server. DateTime in UTC when the object was modified on the server. | [optional] 
**started_date_time** | **datetime** | Required. UTC DateTime when the activityHistoryItem (activity session) was started. Required for timeline history. | [optional] 
**status** | [**MicrosoftGraphStatus**](MicrosoftGraphStatus.md) |  | [optional] 
**user_timezone** | **str** | Optional. The timezone in which the user&#39;s device used to generate the activity was located at activity creation time. Values supplied as Olson IDs in order to support cross-platform representation. | [optional] 
**activity** | [**MicrosoftGraphUserActivity**](MicrosoftGraphUserActivity.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_activity_history_item import MicrosoftGraphActivityHistoryItem

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphActivityHistoryItem from a JSON string
microsoft_graph_activity_history_item_instance = MicrosoftGraphActivityHistoryItem.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphActivityHistoryItem.to_json())

# convert the object into a dict
microsoft_graph_activity_history_item_dict = microsoft_graph_activity_history_item_instance.to_dict()
# create an instance of MicrosoftGraphActivityHistoryItem from a dict
microsoft_graph_activity_history_item_from_dict = MicrosoftGraphActivityHistoryItem.from_dict(microsoft_graph_activity_history_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



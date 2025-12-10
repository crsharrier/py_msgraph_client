# MicrosoftGraphPendingContentUpdate


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**queued_date_time** | **datetime** | Date and time the pending binary operation was queued in UTC time. Read-only. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_pending_content_update import MicrosoftGraphPendingContentUpdate

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphPendingContentUpdate from a JSON string
microsoft_graph_pending_content_update_instance = MicrosoftGraphPendingContentUpdate.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphPendingContentUpdate.to_json())

# convert the object into a dict
microsoft_graph_pending_content_update_dict = microsoft_graph_pending_content_update_instance.to_dict()
# create an instance of MicrosoftGraphPendingContentUpdate from a dict
microsoft_graph_pending_content_update_from_dict = MicrosoftGraphPendingContentUpdate.from_dict(microsoft_graph_pending_content_update_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



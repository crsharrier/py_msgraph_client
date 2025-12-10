# MicrosoftGraphPresenceStatusMessage


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**expiry_date_time** | [**MicrosoftGraphDateTimeTimeZone**](MicrosoftGraphDateTimeTimeZone.md) |  | [optional] 
**message** | [**MicrosoftGraphItemBody**](MicrosoftGraphItemBody.md) |  | [optional] 
**published_date_time** | **datetime** | Time in which the status message was published.Read-only.publishedDateTime isn&#39;t available when you request the presence of another user. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_presence_status_message import MicrosoftGraphPresenceStatusMessage

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphPresenceStatusMessage from a JSON string
microsoft_graph_presence_status_message_instance = MicrosoftGraphPresenceStatusMessage.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphPresenceStatusMessage.to_json())

# convert the object into a dict
microsoft_graph_presence_status_message_dict = microsoft_graph_presence_status_message_instance.to_dict()
# create an instance of MicrosoftGraphPresenceStatusMessage from a dict
microsoft_graph_presence_status_message_from_dict = MicrosoftGraphPresenceStatusMessage.from_dict(microsoft_graph_presence_status_message_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



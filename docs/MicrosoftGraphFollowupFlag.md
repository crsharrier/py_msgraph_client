# MicrosoftGraphFollowupFlag


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**completed_date_time** | [**MicrosoftGraphDateTimeTimeZone**](MicrosoftGraphDateTimeTimeZone.md) |  | [optional] 
**due_date_time** | [**MicrosoftGraphDateTimeTimeZone**](MicrosoftGraphDateTimeTimeZone.md) |  | [optional] 
**flag_status** | [**MicrosoftGraphFollowupFlagStatus**](MicrosoftGraphFollowupFlagStatus.md) |  | [optional] 
**start_date_time** | [**MicrosoftGraphDateTimeTimeZone**](MicrosoftGraphDateTimeTimeZone.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_followup_flag import MicrosoftGraphFollowupFlag

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphFollowupFlag from a JSON string
microsoft_graph_followup_flag_instance = MicrosoftGraphFollowupFlag.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphFollowupFlag.to_json())

# convert the object into a dict
microsoft_graph_followup_flag_dict = microsoft_graph_followup_flag_instance.to_dict()
# create an instance of MicrosoftGraphFollowupFlag from a dict
microsoft_graph_followup_flag_from_dict = MicrosoftGraphFollowupFlag.from_dict(microsoft_graph_followup_flag_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



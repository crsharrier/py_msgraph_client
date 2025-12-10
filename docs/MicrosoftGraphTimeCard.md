# MicrosoftGraphTimeCard


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**created_by** | [**MicrosoftGraphIdentitySet**](MicrosoftGraphIdentitySet.md) |  | [optional] 
**created_date_time** | **datetime** | The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z | [optional] [readonly] 
**last_modified_by** | [**MicrosoftGraphIdentitySet**](MicrosoftGraphIdentitySet.md) |  | [optional] 
**last_modified_date_time** | **datetime** | The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z | [optional] [readonly] 
**breaks** | [**List[MicrosoftGraphTimeCardBreak]**](MicrosoftGraphTimeCardBreak.md) | The list of breaks associated with the timeCard. | [optional] 
**clock_in_event** | [**MicrosoftGraphTimeCardEvent**](MicrosoftGraphTimeCardEvent.md) |  | [optional] 
**clock_out_event** | [**MicrosoftGraphTimeCardEvent**](MicrosoftGraphTimeCardEvent.md) |  | [optional] 
**confirmed_by** | [**MicrosoftGraphConfirmedBy**](MicrosoftGraphConfirmedBy.md) |  | [optional] 
**notes** | [**MicrosoftGraphItemBody**](MicrosoftGraphItemBody.md) |  | [optional] 
**original_entry** | [**MicrosoftGraphTimeCardEntry**](MicrosoftGraphTimeCardEntry.md) |  | [optional] 
**state** | [**MicrosoftGraphTimeCardState**](MicrosoftGraphTimeCardState.md) |  | [optional] 
**user_id** | **str** | User ID to which the timeCard belongs. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_time_card import MicrosoftGraphTimeCard

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphTimeCard from a JSON string
microsoft_graph_time_card_instance = MicrosoftGraphTimeCard.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphTimeCard.to_json())

# convert the object into a dict
microsoft_graph_time_card_dict = microsoft_graph_time_card_instance.to_dict()
# create an instance of MicrosoftGraphTimeCard from a dict
microsoft_graph_time_card_from_dict = MicrosoftGraphTimeCard.from_dict(microsoft_graph_time_card_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



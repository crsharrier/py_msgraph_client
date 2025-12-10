# MicrosoftGraphDayNote


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**created_by** | [**MicrosoftGraphIdentitySet**](MicrosoftGraphIdentitySet.md) |  | [optional] 
**created_date_time** | **datetime** | The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z | [optional] [readonly] 
**last_modified_by** | [**MicrosoftGraphIdentitySet**](MicrosoftGraphIdentitySet.md) |  | [optional] 
**last_modified_date_time** | **datetime** | The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z | [optional] [readonly] 
**day_note_date** | **date** | The date of the day note. | [optional] 
**draft_day_note** | [**MicrosoftGraphItemBody**](MicrosoftGraphItemBody.md) |  | [optional] 
**shared_day_note** | [**MicrosoftGraphItemBody**](MicrosoftGraphItemBody.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_day_note import MicrosoftGraphDayNote

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphDayNote from a JSON string
microsoft_graph_day_note_instance = MicrosoftGraphDayNote.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphDayNote.to_json())

# convert the object into a dict
microsoft_graph_day_note_dict = microsoft_graph_day_note_instance.to_dict()
# create an instance of MicrosoftGraphDayNote from a dict
microsoft_graph_day_note_from_dict = MicrosoftGraphDayNote.from_dict(microsoft_graph_day_note_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



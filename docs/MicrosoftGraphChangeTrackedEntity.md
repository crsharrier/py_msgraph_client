# MicrosoftGraphChangeTrackedEntity


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**created_by** | [**MicrosoftGraphIdentitySet**](MicrosoftGraphIdentitySet.md) |  | [optional] 
**created_date_time** | **datetime** | The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z | [optional] [readonly] 
**last_modified_by** | [**MicrosoftGraphIdentitySet**](MicrosoftGraphIdentitySet.md) |  | [optional] 
**last_modified_date_time** | **datetime** | The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z | [optional] [readonly] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_change_tracked_entity import MicrosoftGraphChangeTrackedEntity

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphChangeTrackedEntity from a JSON string
microsoft_graph_change_tracked_entity_instance = MicrosoftGraphChangeTrackedEntity.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphChangeTrackedEntity.to_json())

# convert the object into a dict
microsoft_graph_change_tracked_entity_dict = microsoft_graph_change_tracked_entity_instance.to_dict()
# create an instance of MicrosoftGraphChangeTrackedEntity from a dict
microsoft_graph_change_tracked_entity_from_dict = MicrosoftGraphChangeTrackedEntity.from_dict(microsoft_graph_change_tracked_entity_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



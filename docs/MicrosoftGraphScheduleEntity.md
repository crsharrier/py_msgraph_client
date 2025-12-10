# MicrosoftGraphScheduleEntity


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**end_date_time** | **datetime** |  | [optional] 
**start_date_time** | **datetime** |  | [optional] 
**theme** | [**MicrosoftGraphScheduleEntityTheme**](MicrosoftGraphScheduleEntityTheme.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_schedule_entity import MicrosoftGraphScheduleEntity

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphScheduleEntity from a JSON string
microsoft_graph_schedule_entity_instance = MicrosoftGraphScheduleEntity.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphScheduleEntity.to_json())

# convert the object into a dict
microsoft_graph_schedule_entity_dict = microsoft_graph_schedule_entity_instance.to_dict()
# create an instance of MicrosoftGraphScheduleEntity from a dict
microsoft_graph_schedule_entity_from_dict = MicrosoftGraphScheduleEntity.from_dict(microsoft_graph_schedule_entity_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



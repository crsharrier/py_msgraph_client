# MicrosoftGraphOpenShiftItem


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**end_date_time** | **datetime** |  | [optional] 
**start_date_time** | **datetime** |  | [optional] 
**theme** | [**MicrosoftGraphScheduleEntityTheme**](MicrosoftGraphScheduleEntityTheme.md) |  | [optional] 
**activities** | [**List[MicrosoftGraphShiftActivity]**](MicrosoftGraphShiftActivity.md) | An incremental part of a shift which can cover details of when and where an employee is during their shift. For example, an assignment or a scheduled break or lunch. Required. | [optional] 
**display_name** | **str** | The shift label of the shiftItem. | [optional] 
**notes** | **str** | The shift notes for the shiftItem. | [optional] 
**open_slot_count** | **float** | Count of the number of slots for the given open shift. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_open_shift_item import MicrosoftGraphOpenShiftItem

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphOpenShiftItem from a JSON string
microsoft_graph_open_shift_item_instance = MicrosoftGraphOpenShiftItem.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphOpenShiftItem.to_json())

# convert the object into a dict
microsoft_graph_open_shift_item_dict = microsoft_graph_open_shift_item_instance.to_dict()
# create an instance of MicrosoftGraphOpenShiftItem from a dict
microsoft_graph_open_shift_item_from_dict = MicrosoftGraphOpenShiftItem.from_dict(microsoft_graph_open_shift_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



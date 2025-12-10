# MicrosoftGraphTimeOffItem


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**end_date_time** | **datetime** |  | [optional] 
**start_date_time** | **datetime** |  | [optional] 
**theme** | [**MicrosoftGraphScheduleEntityTheme**](MicrosoftGraphScheduleEntityTheme.md) |  | [optional] 
**time_off_reason_id** | **str** | ID of the timeOffReason for this timeOffItem. Required. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_time_off_item import MicrosoftGraphTimeOffItem

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphTimeOffItem from a JSON string
microsoft_graph_time_off_item_instance = MicrosoftGraphTimeOffItem.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphTimeOffItem.to_json())

# convert the object into a dict
microsoft_graph_time_off_item_dict = microsoft_graph_time_off_item_instance.to_dict()
# create an instance of MicrosoftGraphTimeOffItem from a dict
microsoft_graph_time_off_item_from_dict = MicrosoftGraphTimeOffItem.from_dict(microsoft_graph_time_off_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



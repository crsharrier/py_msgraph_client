# MicrosoftGraphDeviceActionResult

Device action result

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**action_name** | **str** | Action name | [optional] 
**action_state** | [**MicrosoftGraphActionState**](MicrosoftGraphActionState.md) |  | [optional] 
**last_updated_date_time** | **datetime** | Time the action state was last updated | [optional] 
**start_date_time** | **datetime** | Time the action was initiated | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_device_action_result import MicrosoftGraphDeviceActionResult

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphDeviceActionResult from a JSON string
microsoft_graph_device_action_result_instance = MicrosoftGraphDeviceActionResult.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphDeviceActionResult.to_json())

# convert the object into a dict
microsoft_graph_device_action_result_dict = microsoft_graph_device_action_result_instance.to_dict()
# create an instance of MicrosoftGraphDeviceActionResult from a dict
microsoft_graph_device_action_result_from_dict = MicrosoftGraphDeviceActionResult.from_dict(microsoft_graph_device_action_result_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



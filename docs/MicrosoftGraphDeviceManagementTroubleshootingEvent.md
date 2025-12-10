# MicrosoftGraphDeviceManagementTroubleshootingEvent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**correlation_id** | **str** | Id used for tracing the failure in the service. | [optional] 
**event_date_time** | **datetime** | Time when the event occurred . | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_device_management_troubleshooting_event import MicrosoftGraphDeviceManagementTroubleshootingEvent

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphDeviceManagementTroubleshootingEvent from a JSON string
microsoft_graph_device_management_troubleshooting_event_instance = MicrosoftGraphDeviceManagementTroubleshootingEvent.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphDeviceManagementTroubleshootingEvent.to_json())

# convert the object into a dict
microsoft_graph_device_management_troubleshooting_event_dict = microsoft_graph_device_management_troubleshooting_event_instance.to_dict()
# create an instance of MicrosoftGraphDeviceManagementTroubleshootingEvent from a dict
microsoft_graph_device_management_troubleshooting_event_from_dict = MicrosoftGraphDeviceManagementTroubleshootingEvent.from_dict(microsoft_graph_device_management_troubleshooting_event_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



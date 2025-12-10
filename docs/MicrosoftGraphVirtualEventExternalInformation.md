# MicrosoftGraphVirtualEventExternalInformation


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**application_id** | **str** | Identifier of the application that hosts the externalEventId. Read-only. | [optional] 
**external_event_id** | **str** | The identifier for a virtualEventExternalInformation object that associates the virtual event with an event ID in an external application. This association bundles all the information (both supported and not supported in virtualEvent) into one virtual event object. Optional. If set, the maximum supported length is 256 characters. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_virtual_event_external_information import MicrosoftGraphVirtualEventExternalInformation

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphVirtualEventExternalInformation from a JSON string
microsoft_graph_virtual_event_external_information_instance = MicrosoftGraphVirtualEventExternalInformation.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphVirtualEventExternalInformation.to_json())

# convert the object into a dict
microsoft_graph_virtual_event_external_information_dict = microsoft_graph_virtual_event_external_information_instance.to_dict()
# create an instance of MicrosoftGraphVirtualEventExternalInformation from a dict
microsoft_graph_virtual_event_external_information_from_dict = MicrosoftGraphVirtualEventExternalInformation.from_dict(microsoft_graph_virtual_event_external_information_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



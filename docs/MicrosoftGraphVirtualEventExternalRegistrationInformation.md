# MicrosoftGraphVirtualEventExternalRegistrationInformation


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**referrer** | **str** | A URL or string that represents the location from which the registrant registered. Optional. | [optional] 
**registration_id** | **str** | The identifier for a virtualEventExternalRegistrationInformation object. Optional. If set, the maximum supported length is 256 characters. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_virtual_event_external_registration_information import MicrosoftGraphVirtualEventExternalRegistrationInformation

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphVirtualEventExternalRegistrationInformation from a JSON string
microsoft_graph_virtual_event_external_registration_information_instance = MicrosoftGraphVirtualEventExternalRegistrationInformation.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphVirtualEventExternalRegistrationInformation.to_json())

# convert the object into a dict
microsoft_graph_virtual_event_external_registration_information_dict = microsoft_graph_virtual_event_external_registration_information_instance.to_dict()
# create an instance of MicrosoftGraphVirtualEventExternalRegistrationInformation from a dict
microsoft_graph_virtual_event_external_registration_information_from_dict = MicrosoftGraphVirtualEventExternalRegistrationInformation.from_dict(microsoft_graph_virtual_event_external_registration_information_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



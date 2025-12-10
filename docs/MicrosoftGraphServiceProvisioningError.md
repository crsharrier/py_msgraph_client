# MicrosoftGraphServiceProvisioningError


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**created_date_time** | **datetime** | The date and time at which the error occurred. | [optional] 
**is_resolved** | **bool** | Indicates whether the error has been attended to. | [optional] 
**service_instance** | **str** | Qualified service instance (for example, &#39;SharePoint/Dublin&#39;) that published the service error information. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_service_provisioning_error import MicrosoftGraphServiceProvisioningError

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphServiceProvisioningError from a JSON string
microsoft_graph_service_provisioning_error_instance = MicrosoftGraphServiceProvisioningError.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphServiceProvisioningError.to_json())

# convert the object into a dict
microsoft_graph_service_provisioning_error_dict = microsoft_graph_service_provisioning_error_instance.to_dict()
# create an instance of MicrosoftGraphServiceProvisioningError from a dict
microsoft_graph_service_provisioning_error_from_dict = MicrosoftGraphServiceProvisioningError.from_dict(microsoft_graph_service_provisioning_error_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



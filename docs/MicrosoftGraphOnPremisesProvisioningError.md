# MicrosoftGraphOnPremisesProvisioningError


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**category** | **str** | Category of the provisioning error. Note: Currently, there is only one possible value. Possible value: PropertyConflict - indicates a property value is not unique. Other objects contain the same value for the property. | [optional] 
**occurred_date_time** | **datetime** | The date and time at which the error occurred. | [optional] 
**property_causing_error** | **str** | Name of the directory property causing the error. Current possible values: UserPrincipalName or ProxyAddress | [optional] 
**value** | **str** | Value of the property causing the error. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_on_premises_provisioning_error import MicrosoftGraphOnPremisesProvisioningError

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphOnPremisesProvisioningError from a JSON string
microsoft_graph_on_premises_provisioning_error_instance = MicrosoftGraphOnPremisesProvisioningError.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphOnPremisesProvisioningError.to_json())

# convert the object into a dict
microsoft_graph_on_premises_provisioning_error_dict = microsoft_graph_on_premises_provisioning_error_instance.to_dict()
# create an instance of MicrosoftGraphOnPremisesProvisioningError from a dict
microsoft_graph_on_premises_provisioning_error_from_dict = MicrosoftGraphOnPremisesProvisioningError.from_dict(microsoft_graph_on_premises_provisioning_error_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



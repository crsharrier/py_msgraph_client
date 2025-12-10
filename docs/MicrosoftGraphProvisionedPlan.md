# MicrosoftGraphProvisionedPlan


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**capability_status** | **str** | Condition of the capability assignment. The possible values are Enabled, Warning, Suspended, Deleted, LockedOut. See a detailed description of each value. | [optional] 
**provisioning_status** | **str** | The possible values are:Success - Service is fully provisioned.Disabled - Service is disabled.Error - The service plan isn&#39;t provisioned and is in an error state.PendingInput - The service isn&#39;t provisioned and is awaiting service confirmation.PendingActivation - The service is provisioned but requires explicit activation by an administrator (for example, Intune_O365 service plan)PendingProvisioning - Microsoft has added a new service to the product SKU and it isn&#39;t activated in the tenant. | [optional] 
**service** | **str** | The name of the service; for example, &#39;AccessControlS2S&#39;. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_provisioned_plan import MicrosoftGraphProvisionedPlan

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphProvisionedPlan from a JSON string
microsoft_graph_provisioned_plan_instance = MicrosoftGraphProvisionedPlan.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphProvisionedPlan.to_json())

# convert the object into a dict
microsoft_graph_provisioned_plan_dict = microsoft_graph_provisioned_plan_instance.to_dict()
# create an instance of MicrosoftGraphProvisionedPlan from a dict
microsoft_graph_provisioned_plan_from_dict = MicrosoftGraphProvisionedPlan.from_dict(microsoft_graph_provisioned_plan_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



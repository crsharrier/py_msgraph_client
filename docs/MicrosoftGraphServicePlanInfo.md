# MicrosoftGraphServicePlanInfo


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**applies_to** | **str** | The object the service plan can be assigned to. The possible values are:User - service plan can be assigned to individual users.Company - service plan can be assigned to the entire tenant. | [optional] 
**provisioning_status** | **str** | The provisioning status of the service plan. The possible values are:Success - Service is fully provisioned.Disabled - Service is disabled.Error - The service plan isn&#39;t provisioned and is in an error state.PendingInput - The service isn&#39;t provisioned and is awaiting service confirmation.PendingActivation - The service is provisioned but requires explicit activation by an administrator (for example, Intune_O365 service plan)PendingProvisioning - Microsoft has added a new service to the product SKU and it isn&#39;t activated in the tenant. | [optional] 
**service_plan_id** | **str** | The unique identifier of the service plan. | [optional] 
**service_plan_name** | **str** | The name of the service plan. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_service_plan_info import MicrosoftGraphServicePlanInfo

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphServicePlanInfo from a JSON string
microsoft_graph_service_plan_info_instance = MicrosoftGraphServicePlanInfo.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphServicePlanInfo.to_json())

# convert the object into a dict
microsoft_graph_service_plan_info_dict = microsoft_graph_service_plan_info_instance.to_dict()
# create an instance of MicrosoftGraphServicePlanInfo from a dict
microsoft_graph_service_plan_info_from_dict = MicrosoftGraphServicePlanInfo.from_dict(microsoft_graph_service_plan_info_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



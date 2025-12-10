# MicrosoftGraphDeviceCompliancePolicyState


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**display_name** | **str** | The name of the policy for this policyBase | [optional] 
**platform_type** | [**MicrosoftGraphPolicyPlatformType**](MicrosoftGraphPolicyPlatformType.md) |  | [optional] 
**setting_count** | **float** | Count of how many setting a policy holds | [optional] 
**setting_states** | [**List[MicrosoftGraphDeviceCompliancePolicySettingState]**](MicrosoftGraphDeviceCompliancePolicySettingState.md) |  | [optional] 
**state** | [**MicrosoftGraphComplianceStatus**](MicrosoftGraphComplianceStatus.md) |  | [optional] 
**version** | **float** | The version of the policy | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_device_compliance_policy_state import MicrosoftGraphDeviceCompliancePolicyState

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphDeviceCompliancePolicyState from a JSON string
microsoft_graph_device_compliance_policy_state_instance = MicrosoftGraphDeviceCompliancePolicyState.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphDeviceCompliancePolicyState.to_json())

# convert the object into a dict
microsoft_graph_device_compliance_policy_state_dict = microsoft_graph_device_compliance_policy_state_instance.to_dict()
# create an instance of MicrosoftGraphDeviceCompliancePolicyState from a dict
microsoft_graph_device_compliance_policy_state_from_dict = MicrosoftGraphDeviceCompliancePolicyState.from_dict(microsoft_graph_device_compliance_policy_state_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



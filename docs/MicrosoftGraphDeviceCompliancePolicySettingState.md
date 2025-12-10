# MicrosoftGraphDeviceCompliancePolicySettingState

Device Compilance Policy Setting State for a given device.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**current_value** | **str** | Current value of setting on device | [optional] 
**error_code** | **float** | Error code for the setting | [optional] 
**error_description** | **str** | Error description | [optional] 
**instance_display_name** | **str** | Name of setting instance that is being reported. | [optional] 
**setting** | **str** | The setting that is being reported | [optional] 
**setting_name** | **str** | Localized/user friendly setting name that is being reported | [optional] 
**sources** | [**List[MicrosoftGraphSettingSource]**](MicrosoftGraphSettingSource.md) | Contributing policies | [optional] 
**state** | [**MicrosoftGraphComplianceStatus**](MicrosoftGraphComplianceStatus.md) |  | [optional] 
**user_email** | **str** | UserEmail | [optional] 
**user_id** | **str** | UserId | [optional] 
**user_name** | **str** | UserName | [optional] 
**user_principal_name** | **str** | UserPrincipalName. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_device_compliance_policy_setting_state import MicrosoftGraphDeviceCompliancePolicySettingState

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphDeviceCompliancePolicySettingState from a JSON string
microsoft_graph_device_compliance_policy_setting_state_instance = MicrosoftGraphDeviceCompliancePolicySettingState.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphDeviceCompliancePolicySettingState.to_json())

# convert the object into a dict
microsoft_graph_device_compliance_policy_setting_state_dict = microsoft_graph_device_compliance_policy_setting_state_instance.to_dict()
# create an instance of MicrosoftGraphDeviceCompliancePolicySettingState from a dict
microsoft_graph_device_compliance_policy_setting_state_from_dict = MicrosoftGraphDeviceCompliancePolicySettingState.from_dict(microsoft_graph_device_compliance_policy_setting_state_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



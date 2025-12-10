# MicrosoftGraphConfigurationManagerClientEnabledFeatures

configuration Manager client enabled features

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**compliance_policy** | **bool** | Whether compliance policy is managed by Intune | [optional] 
**device_configuration** | **bool** | Whether device configuration is managed by Intune | [optional] 
**inventory** | **bool** | Whether inventory is managed by Intune | [optional] 
**modern_apps** | **bool** | Whether modern application is managed by Intune | [optional] 
**resource_access** | **bool** | Whether resource access is managed by Intune | [optional] 
**windows_update_for_business** | **bool** | Whether Windows Update for Business is managed by Intune | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_configuration_manager_client_enabled_features import MicrosoftGraphConfigurationManagerClientEnabledFeatures

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphConfigurationManagerClientEnabledFeatures from a JSON string
microsoft_graph_configuration_manager_client_enabled_features_instance = MicrosoftGraphConfigurationManagerClientEnabledFeatures.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphConfigurationManagerClientEnabledFeatures.to_json())

# convert the object into a dict
microsoft_graph_configuration_manager_client_enabled_features_dict = microsoft_graph_configuration_manager_client_enabled_features_instance.to_dict()
# create an instance of MicrosoftGraphConfigurationManagerClientEnabledFeatures from a dict
microsoft_graph_configuration_manager_client_enabled_features_from_dict = MicrosoftGraphConfigurationManagerClientEnabledFeatures.from_dict(microsoft_graph_configuration_manager_client_enabled_features_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



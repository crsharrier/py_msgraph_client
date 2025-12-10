# MicrosoftGraphUserDataSecurityAndGovernance


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**sensitivity_labels** | [**List[MicrosoftGraphSensitivityLabel]**](MicrosoftGraphSensitivityLabel.md) |  | [optional] 
**activities** | [**MicrosoftGraphActivitiesContainer**](MicrosoftGraphActivitiesContainer.md) |  | [optional] 
**protection_scopes** | [**MicrosoftGraphUserProtectionScopeContainer**](MicrosoftGraphUserProtectionScopeContainer.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_user_data_security_and_governance import MicrosoftGraphUserDataSecurityAndGovernance

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphUserDataSecurityAndGovernance from a JSON string
microsoft_graph_user_data_security_and_governance_instance = MicrosoftGraphUserDataSecurityAndGovernance.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphUserDataSecurityAndGovernance.to_json())

# convert the object into a dict
microsoft_graph_user_data_security_and_governance_dict = microsoft_graph_user_data_security_and_governance_instance.to_dict()
# create an instance of MicrosoftGraphUserDataSecurityAndGovernance from a dict
microsoft_graph_user_data_security_and_governance_from_dict = MicrosoftGraphUserDataSecurityAndGovernance.from_dict(microsoft_graph_user_data_security_and_governance_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



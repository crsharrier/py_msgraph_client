# MicrosoftGraphDataSecurityAndGovernance


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**sensitivity_labels** | [**List[MicrosoftGraphSensitivityLabel]**](MicrosoftGraphSensitivityLabel.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_data_security_and_governance import MicrosoftGraphDataSecurityAndGovernance

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphDataSecurityAndGovernance from a JSON string
microsoft_graph_data_security_and_governance_instance = MicrosoftGraphDataSecurityAndGovernance.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphDataSecurityAndGovernance.to_json())

# convert the object into a dict
microsoft_graph_data_security_and_governance_dict = microsoft_graph_data_security_and_governance_instance.to_dict()
# create an instance of MicrosoftGraphDataSecurityAndGovernance from a dict
microsoft_graph_data_security_and_governance_from_dict = MicrosoftGraphDataSecurityAndGovernance.from_dict(microsoft_graph_data_security_and_governance_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



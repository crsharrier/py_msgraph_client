# MicrosoftGraphEmployeeOrgData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cost_center** | **str** | The cost center associated with the user. Returned only on $select. Supports $filter. | [optional] 
**division** | **str** | The name of the division in which the user works. Returned only on $select. Supports $filter. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_employee_org_data import MicrosoftGraphEmployeeOrgData

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphEmployeeOrgData from a JSON string
microsoft_graph_employee_org_data_instance = MicrosoftGraphEmployeeOrgData.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphEmployeeOrgData.to_json())

# convert the object into a dict
microsoft_graph_employee_org_data_dict = microsoft_graph_employee_org_data_instance.to_dict()
# create an instance of MicrosoftGraphEmployeeOrgData from a dict
microsoft_graph_employee_org_data_from_dict = MicrosoftGraphEmployeeOrgData.from_dict(microsoft_graph_employee_org_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



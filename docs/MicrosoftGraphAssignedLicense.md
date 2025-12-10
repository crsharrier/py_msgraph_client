# MicrosoftGraphAssignedLicense


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**disabled_plans** | **List[str]** | A collection of the unique identifiers for plans that have been disabled. IDs are available in servicePlans &gt; servicePlanId in the tenant&#39;s subscribedSkus or serviceStatus &gt; servicePlanId in the tenant&#39;s companySubscription. | [optional] 
**sku_id** | **str** | The unique identifier for the SKU. Corresponds to the skuId from subscribedSkus or companySubscription. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_assigned_license import MicrosoftGraphAssignedLicense

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphAssignedLicense from a JSON string
microsoft_graph_assigned_license_instance = MicrosoftGraphAssignedLicense.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphAssignedLicense.to_json())

# convert the object into a dict
microsoft_graph_assigned_license_dict = microsoft_graph_assigned_license_instance.to_dict()
# create an instance of MicrosoftGraphAssignedLicense from a dict
microsoft_graph_assigned_license_from_dict = MicrosoftGraphAssignedLicense.from_dict(microsoft_graph_assigned_license_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



# MicrosoftGraphLicenseDetails


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**service_plans** | [**List[MicrosoftGraphServicePlanInfo]**](MicrosoftGraphServicePlanInfo.md) | Information about the service plans assigned with the license. Read-only. Not nullable. | [optional] 
**sku_id** | **str** | Unique identifier (GUID) for the service SKU. Equal to the skuId property on the related subscribedSku object. Read-only. | [optional] 
**sku_part_number** | **str** | Unique SKU display name. Equal to the skuPartNumber on the related subscribedSku object; for example, AAD_Premium. Read-only. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_license_details import MicrosoftGraphLicenseDetails

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphLicenseDetails from a JSON string
microsoft_graph_license_details_instance = MicrosoftGraphLicenseDetails.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphLicenseDetails.to_json())

# convert the object into a dict
microsoft_graph_license_details_dict = microsoft_graph_license_details_instance.to_dict()
# create an instance of MicrosoftGraphLicenseDetails from a dict
microsoft_graph_license_details_from_dict = MicrosoftGraphLicenseDetails.from_dict(microsoft_graph_license_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



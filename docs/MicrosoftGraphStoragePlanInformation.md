# MicrosoftGraphStoragePlanInformation


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**upgrade_available** | **bool** | Indicates whether there are higher storage quota plans available. Read-only. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_storage_plan_information import MicrosoftGraphStoragePlanInformation

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphStoragePlanInformation from a JSON string
microsoft_graph_storage_plan_information_instance = MicrosoftGraphStoragePlanInformation.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphStoragePlanInformation.to_json())

# convert the object into a dict
microsoft_graph_storage_plan_information_dict = microsoft_graph_storage_plan_information_instance.to_dict()
# create an instance of MicrosoftGraphStoragePlanInformation from a dict
microsoft_graph_storage_plan_information_from_dict = MicrosoftGraphStoragePlanInformation.from_dict(microsoft_graph_storage_plan_information_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



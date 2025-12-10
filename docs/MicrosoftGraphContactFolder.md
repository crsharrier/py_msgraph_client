# MicrosoftGraphContactFolder


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**display_name** | **str** | The folder&#39;s display name. | [optional] 
**parent_folder_id** | **str** | The ID of the folder&#39;s parent folder. | [optional] 
**child_folders** | [**List[MicrosoftGraphContactFolder]**](MicrosoftGraphContactFolder.md) | The collection of child folders in the folder. Navigation property. Read-only. Nullable. | [optional] 
**contacts** | [**List[MicrosoftGraphContact]**](MicrosoftGraphContact.md) | The contacts in the folder. Navigation property. Read-only. Nullable. | [optional] 
**multi_value_extended_properties** | [**List[MicrosoftGraphMultiValueLegacyExtendedProperty]**](MicrosoftGraphMultiValueLegacyExtendedProperty.md) | The collection of multi-value extended properties defined for the contactFolder. Read-only. Nullable. | [optional] 
**single_value_extended_properties** | [**List[MicrosoftGraphSingleValueLegacyExtendedProperty]**](MicrosoftGraphSingleValueLegacyExtendedProperty.md) | The collection of single-value extended properties defined for the contactFolder. Read-only. Nullable. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_contact_folder import MicrosoftGraphContactFolder

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphContactFolder from a JSON string
microsoft_graph_contact_folder_instance = MicrosoftGraphContactFolder.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphContactFolder.to_json())

# convert the object into a dict
microsoft_graph_contact_folder_dict = microsoft_graph_contact_folder_instance.to_dict()
# create an instance of MicrosoftGraphContactFolder from a dict
microsoft_graph_contact_folder_from_dict = MicrosoftGraphContactFolder.from_dict(microsoft_graph_contact_folder_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



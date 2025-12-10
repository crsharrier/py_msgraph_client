# MicrosoftGraphProtectedApplicationMetadata


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | The name of the integrated application. | [optional] 
**version** | **str** | The version number of the integrated application. | [optional] 
**application_location** | [**MicrosoftGraphPolicyLocation**](MicrosoftGraphPolicyLocation.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_protected_application_metadata import MicrosoftGraphProtectedApplicationMetadata

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphProtectedApplicationMetadata from a JSON string
microsoft_graph_protected_application_metadata_instance = MicrosoftGraphProtectedApplicationMetadata.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphProtectedApplicationMetadata.to_json())

# convert the object into a dict
microsoft_graph_protected_application_metadata_dict = microsoft_graph_protected_application_metadata_instance.to_dict()
# create an instance of MicrosoftGraphProtectedApplicationMetadata from a dict
microsoft_graph_protected_application_metadata_from_dict = MicrosoftGraphProtectedApplicationMetadata.from_dict(microsoft_graph_protected_application_metadata_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



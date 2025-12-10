# MicrosoftGraphIntegratedApplicationMetadata


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | The name of the integrated application. | [optional] 
**version** | **str** | The version number of the integrated application. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_integrated_application_metadata import MicrosoftGraphIntegratedApplicationMetadata

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphIntegratedApplicationMetadata from a JSON string
microsoft_graph_integrated_application_metadata_instance = MicrosoftGraphIntegratedApplicationMetadata.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphIntegratedApplicationMetadata.to_json())

# convert the object into a dict
microsoft_graph_integrated_application_metadata_dict = microsoft_graph_integrated_application_metadata_instance.to_dict()
# create an instance of MicrosoftGraphIntegratedApplicationMetadata from a dict
microsoft_graph_integrated_application_metadata_from_dict = MicrosoftGraphIntegratedApplicationMetadata.from_dict(microsoft_graph_integrated_application_metadata_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



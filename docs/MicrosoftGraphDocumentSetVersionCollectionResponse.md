# MicrosoftGraphDocumentSetVersionCollectionResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**value** | [**List[MicrosoftGraphDocumentSetVersion]**](MicrosoftGraphDocumentSetVersion.md) |  | [optional] 
**odata_next_link** | **str** |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_document_set_version_collection_response import MicrosoftGraphDocumentSetVersionCollectionResponse

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphDocumentSetVersionCollectionResponse from a JSON string
microsoft_graph_document_set_version_collection_response_instance = MicrosoftGraphDocumentSetVersionCollectionResponse.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphDocumentSetVersionCollectionResponse.to_json())

# convert the object into a dict
microsoft_graph_document_set_version_collection_response_dict = microsoft_graph_document_set_version_collection_response_instance.to_dict()
# create an instance of MicrosoftGraphDocumentSetVersionCollectionResponse from a dict
microsoft_graph_document_set_version_collection_response_from_dict = MicrosoftGraphDocumentSetVersionCollectionResponse.from_dict(microsoft_graph_document_set_version_collection_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



# MicrosoftGraphContentTypeCollectionResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**value** | [**List[MicrosoftGraphContentType]**](MicrosoftGraphContentType.md) |  | [optional] 
**odata_next_link** | **str** |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_content_type_collection_response import MicrosoftGraphContentTypeCollectionResponse

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphContentTypeCollectionResponse from a JSON string
microsoft_graph_content_type_collection_response_instance = MicrosoftGraphContentTypeCollectionResponse.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphContentTypeCollectionResponse.to_json())

# convert the object into a dict
microsoft_graph_content_type_collection_response_dict = microsoft_graph_content_type_collection_response_instance.to_dict()
# create an instance of MicrosoftGraphContentTypeCollectionResponse from a dict
microsoft_graph_content_type_collection_response_from_dict = MicrosoftGraphContentTypeCollectionResponse.from_dict(microsoft_graph_content_type_collection_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



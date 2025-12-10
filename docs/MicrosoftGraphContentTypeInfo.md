# MicrosoftGraphContentTypeInfo


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The ID of the content type. | [optional] 
**name** | **str** | The name of the content type. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_content_type_info import MicrosoftGraphContentTypeInfo

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphContentTypeInfo from a JSON string
microsoft_graph_content_type_info_instance = MicrosoftGraphContentTypeInfo.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphContentTypeInfo.to_json())

# convert the object into a dict
microsoft_graph_content_type_info_dict = microsoft_graph_content_type_info_instance.to_dict()
# create an instance of MicrosoftGraphContentTypeInfo from a dict
microsoft_graph_content_type_info_from_dict = MicrosoftGraphContentTypeInfo.from_dict(microsoft_graph_content_type_info_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



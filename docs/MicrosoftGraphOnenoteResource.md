# MicrosoftGraphOnenoteResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**var_self** | **str** | The endpoint where you can get details about the page. Read-only. | [optional] 
**content** | **str** | The content stream | [optional] 
**content_url** | **str** | The URL for downloading the content | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_onenote_resource import MicrosoftGraphOnenoteResource

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphOnenoteResource from a JSON string
microsoft_graph_onenote_resource_instance = MicrosoftGraphOnenoteResource.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphOnenoteResource.to_json())

# convert the object into a dict
microsoft_graph_onenote_resource_dict = microsoft_graph_onenote_resource_instance.to_dict()
# create an instance of MicrosoftGraphOnenoteResource from a dict
microsoft_graph_onenote_resource_from_dict = MicrosoftGraphOnenoteResource.from_dict(microsoft_graph_onenote_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



# MicrosoftGraphContentTypeOrder


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**default** | **bool** | Indicates whether this is the default content type | [optional] 
**position** | **float** | Specifies the position in which the content type appears in the selection UI. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_content_type_order import MicrosoftGraphContentTypeOrder

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphContentTypeOrder from a JSON string
microsoft_graph_content_type_order_instance = MicrosoftGraphContentTypeOrder.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphContentTypeOrder.to_json())

# convert the object into a dict
microsoft_graph_content_type_order_dict = microsoft_graph_content_type_order_instance.to_dict()
# create an instance of MicrosoftGraphContentTypeOrder from a dict
microsoft_graph_content_type_order_from_dict = MicrosoftGraphContentTypeOrder.from_dict(microsoft_graph_content_type_order_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



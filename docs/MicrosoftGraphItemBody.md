# MicrosoftGraphItemBody


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**content** | **str** | The content of the item. | [optional] 
**content_type** | [**MicrosoftGraphBodyType**](MicrosoftGraphBodyType.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_item_body import MicrosoftGraphItemBody

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphItemBody from a JSON string
microsoft_graph_item_body_instance = MicrosoftGraphItemBody.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphItemBody.to_json())

# convert the object into a dict
microsoft_graph_item_body_dict = microsoft_graph_item_body_instance.to_dict()
# create an instance of MicrosoftGraphItemBody from a dict
microsoft_graph_item_body_from_dict = MicrosoftGraphItemBody.from_dict(microsoft_graph_item_body_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



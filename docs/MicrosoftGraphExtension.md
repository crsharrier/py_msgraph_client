# MicrosoftGraphExtension


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_extension import MicrosoftGraphExtension

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphExtension from a JSON string
microsoft_graph_extension_instance = MicrosoftGraphExtension.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphExtension.to_json())

# convert the object into a dict
microsoft_graph_extension_dict = microsoft_graph_extension_instance.to_dict()
# create an instance of MicrosoftGraphExtension from a dict
microsoft_graph_extension_from_dict = MicrosoftGraphExtension.from_dict(microsoft_graph_extension_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



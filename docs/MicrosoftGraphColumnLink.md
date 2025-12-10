# MicrosoftGraphColumnLink


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**name** | **str** | The name of the column  in this content type. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_column_link import MicrosoftGraphColumnLink

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphColumnLink from a JSON string
microsoft_graph_column_link_instance = MicrosoftGraphColumnLink.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphColumnLink.to_json())

# convert the object into a dict
microsoft_graph_column_link_dict = microsoft_graph_column_link_instance.to_dict()
# create an instance of MicrosoftGraphColumnLink from a dict
microsoft_graph_column_link_from_dict = MicrosoftGraphColumnLink.from_dict(microsoft_graph_column_link_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



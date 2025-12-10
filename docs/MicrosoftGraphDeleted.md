# MicrosoftGraphDeleted


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**state** | **str** | Represents the state of the deleted item. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_deleted import MicrosoftGraphDeleted

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphDeleted from a JSON string
microsoft_graph_deleted_instance = MicrosoftGraphDeleted.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphDeleted.to_json())

# convert the object into a dict
microsoft_graph_deleted_dict = microsoft_graph_deleted_instance.to_dict()
# create an instance of MicrosoftGraphDeleted from a dict
microsoft_graph_deleted_from_dict = MicrosoftGraphDeleted.from_dict(microsoft_graph_deleted_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



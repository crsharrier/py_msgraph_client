# MicrosoftGraphShared


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**owner** | [**MicrosoftGraphIdentitySet**](MicrosoftGraphIdentitySet.md) |  | [optional] 
**scope** | **str** | Indicates the scope of how the item is shared. The possible values are: anonymous, organization, or users. Read-only. | [optional] 
**shared_by** | [**MicrosoftGraphIdentitySet**](MicrosoftGraphIdentitySet.md) |  | [optional] 
**shared_date_time** | **datetime** | The UTC date and time when the item was shared. Read-only. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_shared import MicrosoftGraphShared

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphShared from a JSON string
microsoft_graph_shared_instance = MicrosoftGraphShared.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphShared.to_json())

# convert the object into a dict
microsoft_graph_shared_dict = microsoft_graph_shared_instance.to_dict()
# create an instance of MicrosoftGraphShared from a dict
microsoft_graph_shared_from_dict = MicrosoftGraphShared.from_dict(microsoft_graph_shared_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


